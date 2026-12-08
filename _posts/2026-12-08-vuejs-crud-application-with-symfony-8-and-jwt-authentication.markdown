---
layout: post
title:  "Vue.js CRUD application with Symfony 8 and JWT authentication"
date:   2026-12-08 08:46:56
categories: PHP
description: Vue.js CRUD application with Symfony 8 and JWT authentication
keywords: [Andrei Pall, blog, php, symfony, framework]
excerpt: In this tutorial, we will create a complete CRUD web application using Vue.js 3 as the frontend and Symfony 8 as the REST API backend, protected by JSON Web Token (JWT) authentication.
---
In this tutorial, we will create a complete CRUD web application using **Vue.js 3 as the frontend and Symfony 8 as the REST API backend**, protected by JSON Web Token (JWT) authentication.

The application will manage products and allow authenticated users to create, read, update and delete them.

## **1. Technologies used**

| Technology                   | Purpose                         |
| ---------------------------- | ------------------------------- |
| Symfony 8                    | Backend REST API                |
| PHP 8.4+                     | Backend programming language    |
| Doctrine ORM                 | Database operations             |
| MySQL                        | Database                        |
| LexikJWTAuthenticationBundle | JWT authentication              |
| NelmioCorsBundle             | Cross-origin requests           |
| Vue.js 3                     | Frontend framework              |
| Composition API              | Vue component logic             |
| Vue Router                   | Navigation and protected routes |
| Pinia                        | Authentication state management |
| Axios                        | HTTP requests                   |
| Bootstrap 5                  | User interface                  |
| Vite                         | Frontend development and build  |

## **2. Application architecture**

We will create two separate projects:

```
crud-application/
├── backend/       # Symfony 8
└── frontend/      # Vue.js 3
```

The Symfony application will expose the following endpoints:

| HTTP method | Endpoint             | Description       | JWT required |
| ----------- | -------------------- | ----------------- | ------------ |
| POST        | `/api/login_check`   | Authenticate user | No           |
| GET         | `/api/products`      | Get all products  | Yes          |
| GET         | `/api/products/{id}` | Get a product     | Yes          |
| POST        | `/api/products`      | Create a product  | Yes          |
| PUT         | `/api/products/{id}` | Update a product  | Yes          |
| DELETE      | `/api/products/{id}` | Delete a product  | Yes          |

# **Part I – Symfony 8 backend**

## **3. Create the Symfony project**

```
mkdir crud-application
cd crud-application

composer create-project symfony/skeleton:"8.0.*" backend

cd backend
```

Install the required dependencies:

```
composer require symfony/orm-pack
composer require symfony/security-bundle
composer require symfony/validator
composer require symfony/serializer-pack
composer require lexik/jwt-authentication-bundle
composer require nelmio/cors-bundle
composer require --dev symfony/maker-bundle
```

## **4. Configure the MySQL database**

Create the file `.env.local`:

```
DATABASE_URL="mysql://root:password@127.0.0.1:3306/vue_crud?serverVersion=8.0.32&charset=utf8mb4"
```

Replace the credentials and MySQL version with your actual configuration.

Create the database:

```
php bin/console doctrine:database:create
```

## **5. Create the User entity**

Execute:

```
php bin/console make:user
```

Use the following options:

| Question                    | Answer |
| --------------------------- | ------ |
| User class name             | User   |
| Store users in the database | Yes    |
| Unique identifier           | email  |
| Hash user passwords         | Yes    |

The generated entity should look similar to the following.

**src/Entity/User.php**

```
<?php

namespace App\Entity;

use App\Repository\UserRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
use Symfony\Component\Security\Core\User\UserInterface;

#[ORM\Entity(repositoryClass: UserRepository::class)]
#[ORM\Table(name: 'app_user')]
#[ORM\UniqueConstraint(
    name: 'UNIQ_USER_EMAIL',
    fields: ['email']
)]
class User implements UserInterface, PasswordAuthenticatedUserInterface
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 180)]
    private ?string $email = null;

    #[ORM\Column]
    private array $roles = [];

    #[ORM\Column]
    private ?string $password = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getEmail(): ?string
    {
        return $this->email;
    }

    public function setEmail(string $email): static
    {
        $this->email = $email;

        return $this;
    }

    public function getUserIdentifier(): string
    {
        return (string) $this->email;
    }

    public function getRoles(): array
    {
        $roles = $this->roles;
        $roles[] = 'ROLE_USER';

        return array_unique($roles);
    }

    public function setRoles(array $roles): static
    {
        $this->roles = $roles;

        return $this;
    }

    public function getPassword(): ?string
    {
        return $this->password;
    }

    public function setPassword(string $password): static
    {
        $this->password = $password;

        return $this;
    }

    public function eraseCredentials(): void
    {
    }
}
```

## **6. Configure JWT authentication**

We will use `LexikJWTAuthenticationBundle`, which handles JWT generation, signature verification, expiration and authentication.

### **6.1. Generate the JWT keys**

Configure the following variables in `.env.local`:

```
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
JWT_PASSPHRASE=replace_with_a_strong_random_passphrase
```

Generate the private and public keys:

```
php bin/console lexik:jwt:generate-keypair
```

This creates:

```
config/
└── jwt/
    ├── private.pem
    └── public.pem
```

The private key signs the tokens, while the public key verifies their signatures.

Never commit the private key or JWT passphrase to Git.

### **6.2. Configure LexikJWTAuthenticationBundle**

**config/packages/lexik_jwt_authentication.yaml**

```
lexik_jwt_authentication:
    secret_key: '%env(resolve:JWT_SECRET_KEY)%'
    public_key: '%env(resolve:JWT_PUBLIC_KEY)%'
    pass_phrase: '%env(JWT_PASSPHRASE)%'
    token_ttl: 3600
```

The `token_ttl` property specifies the token lifetime in seconds. In this example, a token expires after one hour.

### **6.3. Configure Symfony Security**

**config/packages/security.yaml**

```
security:
    password_hashers:
        Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface: 'auto'

    providers:
        app_user_provider:
            entity:
                class: App\Entity\User
                property: email

    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false

        login:
            pattern: ^/api/login_check$
            stateless: true
            provider: app_user_provider

            json_login:
                check_path: /api/login_check
                username_path: email
                password_path: password

                success_handler: lexik_jwt_authentication.handler.authentication_success
                failure_handler: lexik_jwt_authentication.handler.authentication_failure

        api:
            pattern: ^/api
            stateless: true
            provider: app_user_provider
            jwt: ~

        main:
            lazy: true
            provider: app_user_provider

    access_control:
        - { path: ^/api/login_check$, roles: PUBLIC_ACCESS }
        - { path: ^/api, roles: ROLE_USER }
```

### **Explanation**

| Configuration      | Description                                               |
| ------------------ | --------------------------------------------------------- |
| `password_hashers` | Automatically selects a secure password hashing algorithm |
| `providers`        | Loads users from the database using their email           |
| `json_login`       | Authenticates users using JSON credentials                |
| `stateless: true`  | Disables session-based authentication for the firewall    |
| `jwt: ~`           | Enables JWT authentication                                |
| `PUBLIC_ACCESS`    | Allows unauthenticated access to the login endpoint       |
| `ROLE_USER`        | Requires authentication for all other API endpoints       |

The order of the firewalls is important. The `login` firewall must be placed before the `api` firewall.

### **6.4. Create the authentication route**

Add the following to **config/routes.yaml**, keeping any existing controller route imports:

```
api_login_check:
    path: /api/login_check
    methods: [POST]
```

You do not need to create a login controller. Symfony Security and LexikJWTAuthenticationBundle handle the authentication request automatically.

## **7. Configure CORS**

Because Vue and Symfony will run on different ports, we need to configure Cross-Origin Resource Sharing.

**config/packages/nelmio_cors.yaml**

```
nelmio_cors:
    defaults:
        origin_regex: false
        allow_origin:
            - 'http://localhost:5173'
        allow_methods:
            - GET
            - POST
            - PUT
            - DELETE
            - OPTIONS
        allow_headers:
            - Content-Type
            - Authorization
        max_age: 3600

    paths:
        '^/api/': ~
```

Our applications will run at:

| Application | URL                     |
| ----------- | ----------------------- |
| Symfony     | `http://localhost:8000` |
| Vue.js      | `http://localhost:5173` |

In production, replace the allowed origin with your actual frontend domain.

## **8. Create the Product entity**

Execute:

```
php bin/console make:entity Product
```

Add the following properties:

| Property    | Type    | Length                | Nullable |
| ----------- | ------- | --------------------- | -------- |
| name        | string  | 255                   | No       |
| description | text    | —                     | No       |
| price       | decimal | precision 10, scale 2 | No       |
| quantity    | integer | —                     | No       |

**src/Entity/Product.php**

```
<?php

namespace App\Entity;

use App\Repository\ProductRepository;
use Doctrine\DBAL\Types\Types;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity(repositoryClass: ProductRepository::class)]
class Product
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private ?string $name = null;

    #[ORM\Column(type: Types::TEXT)]
    private ?string $description = null;

    #[ORM\Column(
        type: Types::DECIMAL,
        precision: 10,
        scale: 2
    )]
    private ?string $price = null;

    #[ORM\Column]
    private ?int $quantity = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getName(): ?string
    {
        return $this->name;
    }

    public function setName(string $name): static
    {
        $this->name = $name;

        return $this;
    }

    public function getDescription(): ?string
    {
        return $this->description;
    }

    public function setDescription(string $description): static
    {
        $this->description = $description;

        return $this;
    }

    public function getPrice(): ?string
    {
        return $this->price;
    }

    public function setPrice(string $price): static
    {
        $this->price = $price;

        return $this;
    }

    public function getQuantity(): ?int
    {
        return $this->quantity;
    }

    public function setQuantity(int $quantity): static
    {
        $this->quantity = $quantity;

        return $this;
    }
}
```

We use `DECIMAL` instead of `FLOAT` for the price to avoid floating-point precision problems.

Create and execute the migrations:

```
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

## **9. Create a Product DTO for validation**

Instead of directly assigning user-submitted JSON to the entity, we will use a Data Transfer Object (DTO).

Create the directory `src/Dto`.

**src/Dto/ProductDto.php**

```
<?php

namespace App\Dto;

use Symfony\Component\Validator\Constraints as Assert;

class ProductDto
{
    public function __construct(

        #[Assert\NotBlank]
        #[Assert\Length(max: 255)]
        public readonly string $name,

        #[Assert\NotBlank]
        #[Assert\Length(max: 10000)]
        public readonly string $description,

        #[Assert\NotBlank]
        #[Assert\Regex(
            pattern: '/^\d{1,8}(\.\d{1,2})?$/D',
            message: 'Enter a valid price with up to two decimal places.'
        )]
        public readonly string $price,

        #[Assert\PositiveOrZero]
        #[Assert\LessThanOrEqual(2147483647)]
        public readonly int $quantity

    ) {
    }
}
```

Symfony will automatically deserialize the JSON request into this DTO and validate its properties using the `#[MapRequestPayload]` attribute.

The advantages are:

- Automatic JSON deserialization.
- Automatic server-side validation.
- Separation between API input and database entities.
- Prevention of unintended mass assignment.
- HTTP 422 responses for validation errors.

## **10. Create the Product REST controller**

**src/Controller/Api/ProductController.php**

```
<?php

namespace App\Controller\Api;

use App\Dto\ProductDto;
use App\Entity\Product;
use App\Repository\ProductRepository;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Security\Http\Attribute\IsGranted;

#[Route('/api/products', format: 'json')]
#[IsGranted('ROLE_USER')]
class ProductController extends AbstractController
{
    public function __construct(
        private readonly EntityManagerInterface $entityManager,
        private readonly ProductRepository $productRepository
    ) {
    }

    #[Route('', methods: ['GET'])]
    public function index(): JsonResponse
    {
        $products = $this->productRepository->findBy(
            [],
            ['id' => 'DESC']
        );

        return $this->json(
            array_map(
                fn (Product $product) => $this->toArray($product),
                $products
            )
        );
    }

    #[Route('/{id}', methods: ['GET'])]
    public function show(int $id): JsonResponse
    {
        $product = $this->productRepository->find($id);

        if (!$product) {
            return $this->json(
                ['message' => 'Product not found'],
                Response::HTTP_NOT_FOUND
            );
        }

        return $this->json($this->toArray($product));
    }

    #[Route('', methods: ['POST'])]
    public function create(
        #[MapRequestPayload] ProductDto $dto
    ): JsonResponse {
        $product = new Product();

        $this->populateProduct($product, $dto);

        $this->entityManager->persist($product);
        $this->entityManager->flush();

        return $this->json(
            $this->toArray($product),
            Response::HTTP_CREATED
        );
    }

    #[Route('/{id}', methods: ['PUT'])]
    public function update(
        int $id,
        #[MapRequestPayload] ProductDto $dto
    ): JsonResponse {
        $product = $this->productRepository->find($id);

        if (!$product) {
            return $this->json(
                ['message' => 'Product not found'],
                Response::HTTP_NOT_FOUND
            );
        }

        $this->populateProduct($product, $dto);

        $this->entityManager->flush();

        return $this->json($this->toArray($product));
    }

    #[Route('/{id}', methods: ['DELETE'])]
    public function delete(int $id): Response
    {
        $product = $this->productRepository->find($id);

        if (!$product) {
            return $this->json(
                ['message' => 'Product not found'],
                Response::HTTP_NOT_FOUND
            );
        }

        $this->entityManager->remove($product);
        $this->entityManager->flush();

        return new Response(
            null,
            Response::HTTP_NO_CONTENT
        );
    }

    private function populateProduct(
        Product $product,
        ProductDto $dto
    ): void {
        $product->setName($dto->name);
        $product->setDescription($dto->description);
        $product->setPrice($dto->price);
        $product->setQuantity($dto->quantity);
    }

    private function toArray(Product $product): array
    {
        return [
            'id' => $product->getId(),
            'name' => $product->getName(),
            'description' => $product->getDescription(),
            'price' => $product->getPrice(),
            'quantity' => $product->getQuantity()
        ];
    }
}
```

### **Doctrine operations explained**

| Method      | Description                                    |
| ----------- | ---------------------------------------------- |
| `findBy()`  | Retrieves entities matching specified criteria |
| `find()`    | Retrieves an entity by its primary key         |
| `persist()` | Registers a new entity with Doctrine           |
| `flush()`   | Executes pending database changes              |
| `remove()`  | Marks an entity for deletion                   |

The `#[IsGranted('ROLE_USER')]` attribute provides an additional authorization check at controller level.

## **11. Create a command for adding users**

Instead of exposing a public registration endpoint, we will create a Symfony console command for adding users.

**src/Command/CreateUserCommand.php**

```
<?php

namespace App\Command;

use App\Entity\User;
use App\Repository\UserRepository;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputArgument;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use Symfony\Component\Console\Style\SymfonyStyle;
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

#[AsCommand(
    name: 'app:create-user',
    description: 'Creates a new user'
)]
class CreateUserCommand extends Command
{
    public function __construct(
        private readonly EntityManagerInterface $entityManager,
        private readonly UserPasswordHasherInterface $passwordHasher,
        private readonly UserRepository $userRepository
    ) {
        parent::__construct();
    }

    protected function configure(): void
    {
        $this->addArgument(
            'email',
            InputArgument::REQUIRED,
            'User email'
        );
    }

    protected function execute(
        InputInterface $input,
        OutputInterface $output
    ): int {
        $io = new SymfonyStyle($input, $output);

        $email = $input->getArgument('email');

        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            $io->error('Invalid email address.');

            return Command::FAILURE;
        }

        if ($this->userRepository->findOneBy(['email' => $email])) {
            $io->error('User already exists.');

            return Command::FAILURE;
        }

        $password = $io->askHidden('Enter password');

        if (!$password || strlen($password) < 12) {
            $io->error('Password must contain at least 12 characters.');

            return Command::FAILURE;
        }

        $user = new User();

        $user->setEmail($email);
        $user->setRoles(['ROLE_USER']);

        $user->setPassword(
            $this->passwordHasher->hashPassword(
                $user,
                $password
            )
        );

        $this->entityManager->persist($user);
        $this->entityManager->flush();

        $io->success('User created successfully.');

        return Command::SUCCESS;
    }
}
```

Create a user:

```
php bin/console app:create-user admin@example.com
```

You will be prompted to enter a password without displaying it in the terminal.

## **12. Start and test the Symfony API**

Start the Symfony development server:

```
symfony server:start --no-tls --port=8000
```

Alternatively, if you do not have Symfony CLI:

```
php -S localhost:8000 -t public public/index.php
```

### **Authenticate the user**

Send the following request using Postman or another REST client:

```
POST http://localhost:8000/api/login_check
Content-Type: application/json
```

Request body:

```
{
    "email": "admin@example.com",
    "password": "your-password"
}
```

Response:

```
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9..."
}
```

### **Create a product**

```
POST http://localhost:8000/api/products
Content-Type: application/json
Authorization: Bearer YOUR_JWT_TOKEN
```

Request body:

```
{
    "name": "Laptop",
    "description": "Lenovo ThinkPad",
    "price": "1200.00",
    "quantity": 10
}
```

Response:

```
{
    "id": 1,
    "name": "Laptop",
    "description": "Lenovo ThinkPad",
    "price": "1200.00",
    "quantity": 10
}
```

### **Get all products**

```
GET http://localhost:8000/api/products
Authorization: Bearer YOUR_JWT_TOKEN
```

If you try to access this endpoint without a valid JWT, Symfony will return HTTP `401 Unauthorized`.

# **Part II – Vue.js 3 frontend**

## **13. Create the Vue.js project**

From the `crud-application` directory:

```
npm create vue@latest frontend
```

Select the following options:

| Option             | Selection |
| ------------------ | --------- |
| TypeScript         | No        |
| JSX                | No        |
| Vue Router         | Yes       |
| Pinia              | Yes       |
| Vitest             | No        |
| End-to-end testing | No        |
| ESLint             | Yes       |
| Prettier           | Yes       |

Install the dependencies:

```
cd frontend

npm install
npm install axios bootstrap bootstrap-icons
```

We will use JavaScript and the Vue Composition API with the `<script setup>` syntax.

## **14. Frontend directory structure**

```
frontend/
├── .env
├── package.json
├── vite.config.js
└── src/
    ├── assets/
    ├── components/
    │   ├── AppNavbar.vue
    │   └── ProductForm.vue
    ├── router/
    │   └── index.js
    ├── services/
    │   ├── api.js
    │   ├── auth.service.js
    │   └── product.service.js
    ├── stores/
    │   └── auth.js
    ├── views/
    │   ├── LoginView.vue
    │   ├── ProductListView.vue
    │   ├── ProductCreateView.vue
    │   └── ProductEditView.vue
    ├── App.vue
    └── main.js
```

This structure separates the presentation layer, authentication state, routing and HTTP requests.

## **15. Configure environment variables**

**.env**

```
VITE_API_URL=http://localhost:8000/api
```

For production, you can create `.env.production`:

```
VITE_API_URL=https://api.example.com/api
```

Vite exposes variables starting with `VITE_` to the frontend application.

Do not store passwords, private keys or other secrets in these variables because they are included in the frontend build.

## **16. Configure Axios**

**src/services/api.js**

```
import axios from 'axios'

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL,

    headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json'
    },

    timeout: 15000
})

export default api
```

This creates a reusable Axios instance that will be used by all services.

## **17. Create the authentication service**

**src/services/auth.service.js**

```
import api from './api'

export default {
    login(credentials) {
        return api.post('/login_check', credentials)
    }
}
```

The authentication service is responsible for sending the user's credentials to Symfony.

## **18. Create the Pinia authentication store**

**src/stores/auth.js**

```
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import authService from '../services/auth.service'

export const useAuthStore = defineStore('auth', () => {

    const token = ref(
        sessionStorage.getItem('token') || null
    )

    const email = ref(
        sessionStorage.getItem('email') || null
    )

    const isAuthenticated = computed(() => {
        return !!token.value
    })

    async function login(credentials) {
        const response = await authService.login(credentials)

        token.value = response.data.token
        email.value = credentials.email

        sessionStorage.setItem('token', token.value)
        sessionStorage.setItem('email', email.value)
    }

    function logout() {
        token.value = null
        email.value = null

        sessionStorage.removeItem('token')
        sessionStorage.removeItem('email')
    }

    return {
        token,
        email,
        isAuthenticated,
        login,
        logout
    }
})
```

### **Pinia properties explained**

| Property          | Description                                       |
| ----------------- | ------------------------------------------------- |
| `ref()`           | Creates reactive state                            |
| `computed()`      | Creates a derived reactive value                  |
| `token`           | Stores the JWT                                    |
| `email`           | Stores the authenticated user's email for display |
| `isAuthenticated` | Indicates whether a token is present              |
| `login()`         | Authenticates and stores the token                |
| `logout()`        | Removes the authentication information            |

We use `sessionStorage` so the authentication state survives page refreshes but is normally cleared when the browser tab is closed.

**Security note:** `sessionStorage` is accessible to JavaScript and therefore vulnerable to token theft through XSS. For a higher-security production application, consider an HttpOnly cookie-based authentication architecture.

## **19. Configure Axios interceptors**

Interceptors allow us to automatically attach the JWT to requests and handle expired or invalid tokens globally.

Update **src/services/api.js**:

```
import axios from 'axios'

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL,

    headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json'
    },

    timeout: 15000
})

export function setupInterceptors(authStore, router) {

    api.interceptors.request.use(config => {

        if (
            authStore.token &&
            config.url !== '/login_check'
        ) {
            config.headers.Authorization =
                `Bearer ${authStore.token}`
        }

        return config
    })

    api.interceptors.response.use(
        response => response,

        error => {

            if (
                error.response?.status === 401 &&
                error.config?.url !== '/login_check'
            ) {
                authStore.logout()

                router.replace({
                    name: 'login'
                })
            }

            return Promise.reject(error)
        }
    )
}

export default api
```

### **How JWT authentication works**

After login, every protected request automatically includes:

```
Authorization: Bearer eyJ0eXAiOiJKV1Qi...
```

If Symfony returns HTTP 401, the response interceptor removes the token and redirects the user to the login page.

## **20. Create the Product service**

**src/services/product.service.js**

```
import api from './api'

export default {

    getAll() {
        return api.get('/products')
    },

    getById(id) {
        return api.get(`/products/${id}`)
    },

    create(product) {
        return api.post('/products', product)
    },

    update(id, product) {
        return api.put(`/products/${id}`, product)
    },

    delete(id) {
        return api.delete(`/products/${id}`)
    }
}
```

By using a service, Vue components do not need to know the backend API implementation details.

## **21. Configure Vue Router and route guards**

**src/router/index.js**

```
import {
    createRouter,
    createWebHistory
} from 'vue-router'

import { useAuthStore } from '../stores/auth'

const router = createRouter({

    history: createWebHistory(import.meta.env.BASE_URL),

    routes: [
        {
            path: '/',
            redirect: '/products'
        },
        {
            path: '/login',
            name: 'login',
            component: () => import('../views/LoginView.vue'),
            meta: {
                guestOnly: true
            }
        },
        {
            path: '/products',
            name: 'products',
            component: () => import('../views/ProductListView.vue'),
            meta: {
                requiresAuth: true
            }
        },
        {
            path: '/products/create',
            name: 'product-create',
            component: () => import('../views/ProductCreateView.vue'),
            meta: {
                requiresAuth: true
            }
        },
        {
            path: '/products/:id/edit',
            name: 'product-edit',
            component: () => import('../views/ProductEditView.vue'),
            meta: {
                requiresAuth: true
            }
        },
        {
            path: '/:pathMatch(.*)*',
            redirect: '/products'
        }
    ]
})

router.beforeEach(to => {

    const authStore = useAuthStore()

    if (
        to.meta.requiresAuth &&
        !authStore.isAuthenticated
    ) {
        return {
            name: 'login'
        }
    }

    if (
        to.meta.guestOnly &&
        authStore.isAuthenticated
    ) {
        return {
            name: 'products'
        }
    }

    return true
})

export default router
```

### **Route guard logic**

Protected route navigation. Actual JWT validity is verified by Symfony, not by the Vue route guard.

The `meta.requiresAuth` property identifies protected pages.

The `meta.guestOnly` property prevents authenticated users from accessing the login page.

The route guard improves the user experience, but **Symfony is responsible for enforcing security**.

## **22. Configure the main Vue application**

**src/main.js**

```
import { createApp } from 'vue'
import { createPinia } from 'pinia'

import App from './App.vue'
import router from './router'

import { useAuthStore } from './stores/auth'
import { setupInterceptors } from './services/api'

import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
import 'bootstrap-icons/font/bootstrap-icons.css'

const app = createApp(App)

const pinia = createPinia()

app.use(pinia)

const authStore = useAuthStore(pinia)

setupInterceptors(authStore, router)

app.use(router)

app.mount('#app')
```

## **23. Create the navigation component**

**src/components/AppNavbar.vue**

```
<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const router = useRouter()
const authStore = useAuthStore()

function logout() {
    authStore.logout()
    router.replace({ name: 'login' })
}
</script>

<template>
    <nav class="navbar navbar-dark bg-dark">
        <div class="container">

            <RouterLink
                to="/products"
                class="navbar-brand"
            >
                Product Manager
            </RouterLink>

            <div
                v-if="authStore.isAuthenticated"
                class="d-flex align-items-center gap-3"
            >
                <span class="text-white">
                    {{ authStore.email }}
                </span>

                <button
                    class="btn btn-outline-light"
                    @click="logout"
                >
                    <i class="bi bi-box-arrow-right"></i>
                    Logout
                </button>
            </div>

        </div>
    </nav>
</template>
```

## **24. Create the App component**

**src/App.vue**

```
<script setup>
import AppNavbar from './components/AppNavbar.vue'
</script>

<template>

    <AppNavbar />

    <main class="container py-4">
        <RouterView />
    </main>

</template>

<style>
body {
    background-color: #f5f6f8;
}
</style>
```

`RouterView` displays the component associated with the current route.

## **25. Create the login page**

**src/views/LoginView\.vue**

```
<script setup>
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const router = useRouter()
const authStore = useAuthStore()

const credentials = reactive({
    email: '',
    password: ''
})

const error = ref('')
const loading = ref(false)

async function login() {

    error.value = ''
    loading.value = true

    try {

        await authStore.login(credentials)

        router.replace({
            name: 'products'
        })

    } catch (e) {

        error.value = e.response?.status === 401
            ? 'Invalid email or password.'
            : 'Unable to connect to the server.'

    } finally {

        loading.value = false
    }
}
</script>

<template>

    <div class="row justify-content-center mt-5">

        <div class="col-md-6 col-lg-4">

            <div class="card shadow-sm">

                <div class="card-body p-4">

                    <h2 class="text-center mb-4">
                        Login
                    </h2>

                    <div
                        v-if="error"
                        class="alert alert-danger"
                        role="alert"
                    >
                        {{ error }}
                    </div>

                    <form @submit.prevent="login">

                        <div class="mb-3">

                            <label
                                for="email"
                                class="form-label"
                            >
                                Email address
                            </label>

                            <input
                                id="email"
                                v-model="credentials.email"
                                type="email"
                                class="form-control"
                                autocomplete="username"
                                required
                            >

                        </div>

                        <div class="mb-3">

                            <label
                                for="password"
                                class="form-label"
                            >
                                Password
                            </label>

                            <input
                                id="password"
                                v-model="credentials.password"
                                type="password"
                                class="form-control"
                                autocomplete="current-password"
                                required
                            >

                        </div>

                        <button
                            type="submit"
                            class="btn btn-primary w-100"
                            :disabled="loading"
                        >
                            {{ loading ? 'Signing in...' : 'Login' }}
                        </button>

                    </form>

                </div>

            </div>

        </div>

    </div>

</template>
```

The login page will look approximately like this:

Product Manager

# **Login**

Email address

admin\@example.com

Password

••••••••••••

Login

### **Vue directives used**

| Directive         | Description                                         |
| ----------------- | --------------------------------------------------- |
| `v-model`         | Two-way data binding                                |
| `v-if`            | Conditional rendering                               |
| `@submit.prevent` | Handles form submission without refreshing the page |
| `:disabled`       | Dynamically disables an element                     |
| `{{ }}`           | Displays reactive values                            |

## **26. Create the Product List page**

**src/views/ProductListView\.vue**

```
<script setup>
import { ref, onMounted } from 'vue'
import productService from '../services/product.service'

const products = ref([])
const loading = ref(true)
const error = ref('')
const deletingId = ref(null)

async function loadProducts() {

    loading.value = true
    error.value = ''

    try {

        const response = await productService.getAll()

        products.value = response.data

    } catch (e) {

        error.value = 'Unable to load products.'

    } finally {

        loading.value = false
    }
}

async function deleteProduct(product) {

    if (!window.confirm(`Delete "${product.name}"?`)) {
        return
    }

    deletingId.value = product.id
    error.value = ''

    try {

        await productService.delete(product.id)

        products.value = products.value.filter(
            item => item.id !== product.id
        )

    } catch (e) {

        error.value = 'Unable to delete product.'

    } finally {

        deletingId.value = null
    }
}

onMounted(loadProducts)
</script>

<template>

    <div class="d-flex justify-content-between align-items-center mb-4">

        <h2>Products</h2>

        <RouterLink
            :to="{ name: 'product-create' }"
            class="btn btn-primary"
        >
            <i class="bi bi-plus-lg"></i>
            Add product
        </RouterLink>

    </div>

    <div
        v-if="error"
        class="alert alert-danger"
        role="alert"
    >
        {{ error }}
    </div>

    <div
        v-if="loading"
        class="text-center p-5"
        role="status"
    >
        <div class="spinner-border text-primary"></div>
        <span class="visually-hidden">Loading products</span>
    </div>

    <div
        v-else
        class="card shadow-sm"
    >

        <div class="table-responsive">

            <table class="table table-hover align-middle mb-0">

                <thead class="table-light">

                    <tr>
                        <th scope="col">ID</th>
                        <th scope="col">Name</th>
                        <th scope="col">Description</th>
                        <th scope="col">Price</th>
                        <th scope="col">Quantity</th>
                        <th scope="col">Actions</th>
                    </tr>

                </thead>

                <tbody>

                    <tr
                        v-for="product in products"
                        :key="product.id"
                    >

                        <td>{{ product.id }}</td>

                        <td>{{ product.name }}</td>

                        <td>{{ product.description }}</td>

                        <td>
                            €{{ Number(product.price).toFixed(2) }}
                        </td>

                        <td>{{ product.quantity }}</td>

                        <td>

                            <div class="d-flex gap-2">

                                <RouterLink
                                    :to="{
                                        name: 'product-edit',
                                        params: { id: product.id }
                                    }"
                                    class="btn btn-sm btn-outline-primary"
                                >
                                    <i class="bi bi-pencil"></i>
                                    Edit
                                </RouterLink>

                                <button
                                    class="btn btn-sm btn-outline-danger"
                                    :disabled="deletingId !== null"
                                    @click="deleteProduct(product)"
                                >
                                    <i class="bi bi-trash"></i>
                                    Delete
                                </button>

                            </div>

                        </td>

                    </tr>

                    <tr v-if="products.length === 0">

                        <td
                            colspan="6"
                            class="text-center text-muted p-4"
                        >
                            No products found.
                        </td>

                    </tr>

                </tbody>

            </table>

        </div>

    </div>

</template>
```

The `onMounted()` lifecycle hook executes `loadProducts()` when the component is mounted.

The `v-for` directive iterates over the products returned by Symfony.

### **Product management interface preview**

The following is an interactive illustration of the CRUD interface using sample data. It is not connected to the Symfony API.

Product Manager

admin\@example.com

# **Products**

&#x20;Add product

| **Name**                            | **Price** | **Qty** | **Actions** |
| ----------------------------------- | --------- | ------- | ----------- |
| **Laptop**<br>Lenovo ThinkPad       | €1200.00  | 10      |             |
| **Monitor**<br>27-inch display      | €299.99   | 15      |             |
| **Keyboard**<br>Mechanical keyboard | €89.99    | 25      |             |

3 products · Interactive frontend demonstration

## **27. Create a reusable Product Form component**

Instead of duplicating the form in the create and edit pages, we will create a reusable component.

**src/components/ProductForm.vue**

```
<script setup>
import { reactive } from 'vue'

const props = defineProps({

    initialValues: {
        type: Object,
        default: () => ({
            name: '',
            description: '',
            price: '',
            quantity: 0
        })
    },

    loading: {
        type: Boolean,
        default: false
    },

    submitLabel: {
        type: String,
        default: 'Save product'
    },

    errors: {
        type: Object,
        default: () => ({})
    }
})

const emit = defineEmits(['submit'])

const form = reactive({
    name: props.initialValues.name,
    description: props.initialValues.description,
    price: props.initialValues.price,
    quantity: props.initialValues.quantity
})

function submitForm() {

    emit('submit', {
        name: form.name,
        description: form.description,
        price: String(form.price),
        quantity: Number(form.quantity)
    })
}
</script>

<template>

    <form @submit.prevent="submitForm">

        <div class="mb-3">

            <label for="name" class="form-label">
                Product name
            </label>

            <input
                id="name"
                v-model.trim="form.name"
                type="text"
                class="form-control"
                :class="{ 'is-invalid': errors.name }"
                maxlength="255"
                required
            >

            <div class="invalid-feedback">
                {{ errors.name }}
            </div>

        </div>

        <div class="mb-3">

            <label for="description" class="form-label">
                Description
            </label>

            <textarea
                id="description"
                v-model.trim="form.description"
                class="form-control"
                :class="{ 'is-invalid': errors.description }"
                rows="4"
                maxlength="10000"
                required
            ></textarea>

            <div class="invalid-feedback">
                {{ errors.description }}
            </div>

        </div>

        <div class="row">

            <div class="col-md-6 mb-3">

                <label for="price" class="form-label">
                    Price
                </label>

                <input
                    id="price"
                    v-model="form.price"
                    type="number"
                    class="form-control"
                    :class="{ 'is-invalid': errors.price }"
                    min="0"
                    max="99999999.99"
                    step="0.01"
                    required
                >

                <div class="invalid-feedback">
                    {{ errors.price }}
                </div>

            </div>

            <div class="col-md-6 mb-3">

                <label for="quantity" class="form-label">
                    Quantity
                </label>

                <input
                    id="quantity"
                    v-model.number="form.quantity"
                    type="number"
                    class="form-control"
                    :class="{ 'is-invalid': errors.quantity }"
                    min="0"
                    max="2147483647"
                    step="1"
                    required
                >

                <div class="invalid-feedback">
                    {{ errors.quantity }}
                </div>

            </div>

        </div>

        <div class="d-flex gap-2">

            <button
                type="submit"
                class="btn btn-primary"
                :disabled="loading"
            >
                {{ loading ? 'Saving...' : submitLabel }}
            </button>

            <RouterLink
                :to="{ name: 'products' }"
                class="btn btn-secondary"
            >
                Cancel
            </RouterLink>

        </div>

    </form>

</template>
```

### **Component communication**

`defineProps()` receives data from the parent component, while `defineEmits()` sends events back to the parent component.

The form component does not perform HTTP requests itself. Its parent decides whether to create or update a product.

## **28. Create the Add Product page**

**src/views/ProductCreateView\.vue**

```
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

import ProductForm from '../components/ProductForm.vue'
import productService from '../services/product.service'

const router = useRouter()

const loading = ref(false)
const error = ref('')
const errors = ref({})

async function createProduct(product) {

    loading.value = true
    error.value = ''
    errors.value = {}

    try {

        await productService.create(product)

        router.push({
            name: 'products'
        })

    } catch (e) {

        if (e.response?.status === 422) {

            const violations =
                e.response.data.violations || []

            violations.forEach(violation => {

                errors.value[violation.propertyPath] =
                    violation.title

            })

            error.value = 'Please check the submitted values.'

        } else {

            error.value = 'Unable to create product.'
        }

    } finally {

        loading.value = false
    }
}
</script>

<template>

    <div class="row justify-content-center">

        <div class="col-lg-8">

            <div class="card shadow-sm">

                <div class="card-body p-4">

                    <h2 class="mb-4">
                        Create product
                    </h2>

                    <div
                        v-if="error"
                        class="alert alert-danger"
                        role="alert"
                    >
                        {{ error }}
                    </div>

                    <ProductForm
                        :loading="loading"
                        :errors="errors"
                        submit-label="Create product"
                        @submit="createProduct"
                    />

                </div>

            </div>

        </div>

    </div>

</template>
```

When the form emits the `submit` event, the parent calls `productService.create()`.

After successful creation, the user is redirected to the product list.

## **29. Create the Edit Product page**

**src/views/ProductEditView\.vue**

```
<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import ProductForm from '../components/ProductForm.vue'
import productService from '../services/product.service'

const route = useRoute()
const router = useRouter()

const product = ref(null)
const loading = ref(true)
const saving = ref(false)
const error = ref('')
const errors = ref({})

async function loadProduct() {

    loading.value = true
    error.value = ''

    try {

        const response = await productService.getById(
            route.params.id
        )

        product.value = response.data

    } catch (e) {

        error.value = e.response?.status === 404
            ? 'Product not found.'
            : 'Unable to load product.'

    } finally {

        loading.value = false
    }
}

async function updateProduct(data) {

    saving.value = true
    error.value = ''
    errors.value = {}

    try {

        await productService.update(
            route.params.id,
            data
        )

        router.push({
            name: 'products'
        })

    } catch (e) {

        if (e.response?.status === 422) {

            const violations =
                e.response.data.violations || []

            violations.forEach(violation => {

                errors.value[violation.propertyPath] =
                    violation.title

            })

            error.value = 'Please check the submitted values.'

        } else {

            error.value = 'Unable to update product.'
        }

    } finally {

        saving.value = false
    }
}

onMounted(loadProduct)
</script>

<template>

    <div class="row justify-content-center">

        <div class="col-lg-8">

            <div class="card shadow-sm">

                <div class="card-body p-4">

                    <h2 class="mb-4">
                        Edit product
                    </h2>

                    <div
                        v-if="error"
                        class="alert alert-danger"
                        role="alert"
                    >
                        {{ error }}
                    </div>

                    <div
                        v-if="loading"
                        class="text-center p-4"
                        role="status"
                    >
                        <div class="spinner-border text-primary"></div>
                        <span class="visually-hidden">Loading product</span>
                    </div>

                    <ProductForm
                        v-else-if="product"
                        :initial-values="product"
                        :loading="saving"
                        :errors="errors"
                        submit-label="Update product"
                        @submit="updateProduct"
                    />

                    <RouterLink
                        v-else
                        :to="{ name: 'products' }"
                        class="btn btn-secondary"
                    >
                        Back to products
                    </RouterLink>

                </div>

            </div>

        </div>

    </div>

</template>
```

The `useRoute()` function provides access to the current route parameters.

For example, when accessing:

```
http://localhost:5173/products/5/edit
```

The following expression returns `5`:

```
route.params.id
```

The component uses this ID to retrieve and update the corresponding product.

# **Part III – Running and deploying the application**

## **30. Start the applications**

Open two terminals.

**Terminal 1 – Symfony**

```
cd crud-application/backend

symfony server:start --no-tls --port=8000
```

**Terminal 2 – Vue.js**

```
cd crud-application/frontend

npm run dev -- --port 5173 --strictPort
```

Open the application:

[http://localhost:5173](http://localhost:5173?utm_source=chatgpt.com)

You should be automatically redirected to the login page.

After authentication, you will be able to manage the products stored in the MySQL database.

## **31. HTTP response status codes**

The application uses the following HTTP status codes:

| Status | Meaning               | Example                         |
| ------ | --------------------- | ------------------------------- |
| 200    | OK                    | Product retrieved or updated    |
| 201    | Created               | Product successfully created    |
| 204    | No Content            | Product successfully deleted    |
| 400    | Bad Request           | Malformed JSON                  |
| 401    | Unauthorized          | Missing, invalid or expired JWT |
| 403    | Forbidden             | Insufficient permissions        |
| 404    | Not Found             | Product does not exist          |
| 422    | Unprocessable Content | Validation failed               |
| 500    | Internal Server Error | Unexpected backend error        |

## **32. Deploy Vue.js without a Node.js server**

Vue.js does not require a Node.js server in production. Node.js is only required during development and building the application.

Build the frontend:

```
npm run build
```

Vite generates the following directory:

```
frontend/dist/
├── index.html
└── assets/
    ├── index-xxxxx.js
    └── index-xxxxx.css
```

Copy the contents of `dist` to your Nginx web directory.

### **Nginx configuration for Vue and Symfony on the same domain**

You can serve both applications from the same domain to avoid cross-origin requests in production.

Update the Vue production environment before building:

**.env.production**

```
VITE_API_URL=/api
```

Example Nginx configuration:

```
server {
    listen 80;

    server_name products.example.com;

    root /var/www/frontend/dist;

    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        include fastcgi_params;

        fastcgi_param SCRIPT_FILENAME /var/www/backend/public/index.php;
        fastcgi_param SCRIPT_NAME /index.php;
        fastcgi_param DOCUMENT_ROOT /var/www/backend/public;
        fastcgi_param HTTP_AUTHORIZATION $http_authorization;

        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\. {
        deny all;
    }
}
```

Adjust the PHP-FPM socket and directory paths according to your server configuration. Configure HTTPS before making the application publicly available.

The `try_files` directive is necessary because Vue Router uses HTML5 history mode.

Without it, refreshing a page such as `/products/5/edit` would return a 404 error from Nginx.

# **Part IV – JWT security considerations**

## **33. Where should JWT tokens be stored?**

There are several options for storing JWT tokens in a Vue application.

| Storage           | Survives refresh           | Accessible by JavaScript | Main consideration              |
| ----------------- | -------------------------- | ------------------------ | ------------------------------- |
| `localStorage`    | Yes                        | Yes                      | Persistent XSS token theft risk |
| `sessionStorage`  | Yes                        | Yes                      | XSS token theft risk            |
| Pinia memory only | No                         | Yes                      | Token lost on refresh           |
| HttpOnly cookie   | Yes, depending on lifetime | No                       | Requires CSRF protection        |

For this tutorial, we use `sessionStorage` because it makes the Bearer token authentication flow straightforward.

For production applications with sensitive information, I recommend considering HttpOnly, Secure and appropriately configured SameSite cookies, together with CSRF protection.

## **34. JWT access tokens and refresh tokens**

Currently, our JWT expires after one hour. When that happens, the user must authenticate again.

A more advanced implementation would use two tokens:

| Token         | Example lifetime | Purpose                   |
| ------------- | ---------------- | ------------------------- |
| Access token  | 15 minutes       | Authenticate API requests |
| Refresh token | 7 days           | Obtain a new access token |

You can implement refresh tokens in Symfony using:

```
composer require gesdinet/jwt-refresh-token-bundle
```

Refresh tokens allow users to remain authenticated without having to repeatedly enter their credentials. They are an optional extension and are not implemented in the code above.

## **35. Enable login rate limiting**

To protect the login endpoint against brute-force attacks, install the Symfony Rate Limiter component:

```
composer require symfony/rate-limiter
```

Add the following configuration inside the `login` firewall in `security.yaml`:

```
login:
    pattern: ^/api/login_check$
    stateless: true
    provider: app_user_provider

    login_throttling:
        max_attempts: 5
        interval: '1 minute'

    json_login:
        check_path: /api/login_check
        username_path: email
        password_path: password

        success_handler: lexik_jwt_authentication.handler.authentication_success
        failure_handler: lexik_jwt_authentication.handler.authentication_failure
```

This limits repeated failed authentication attempts using Symfony's login throttling mechanism.

## **36. Role-based authorization**

You can also restrict certain operations to administrators.

For example, to allow only administrators to delete products:

```
#[Route('/{id}', methods: ['DELETE'])]
#[IsGranted('ROLE_ADMIN')]
public function delete(int $id): Response
{
    // Delete product
}
```

Configure role inheritance in `security.yaml`:

```
security:
    role_hierarchy:
        ROLE_ADMIN: ROLE_USER
```

An administrator will inherit all permissions assigned to `ROLE_USER`.

For more complex permissions, such as allowing users to edit only products they own, use Symfony Security Voters.

## **37. Production security checklist**

### **Security checklist**

0 of 12 completed

Enable HTTPS on the frontend and backend.

Keep JWT private keys and passphrases outside Git.

Configure restrictive CORS origins.

Enable login rate limiting.

Validate all API request data on the backend.

Implement appropriate role-based or object-level authorization.

Configure a Content Security Policy to mitigate XSS.

Use short-lived access tokens and consider refresh token rotation.

Implement server-side token revocation if immediate logout is required.

Disable Symfony debug mode in production.

Add automated authentication and CRUD tests.

Regularly audit Composer and npm dependencies.

## **38. Recommended backend project structure**

As the Symfony application grows, I recommend organizing it as follows:

```
backend/
├── config/
│   ├── jwt/
│   ├── packages/
│   │   ├── security.yaml
│   │   ├── lexik_jwt_authentication.yaml
│   │   └── nelmio_cors.yaml
│   └── routes.yaml
├── migrations/
├── public/
│   └── index.php
├── src/
│   ├── Command/
│   │   └── CreateUserCommand.php
│   ├── Controller/
│   │   └── Api/
│   │       └── ProductController.php
│   ├── Dto/
│   │   └── ProductDto.php
│   ├── Entity/
│   │   ├── Product.php
│   │   └── User.php
│   ├── Repository/
│   │   ├── ProductRepository.php
│   │   └── UserRepository.php
│   ├── Security/
│   └── Service/
├── tests/
├── .env
├── .env.local
└── composer.json
```

For larger applications, business logic should be moved from controllers into dedicated service classes.

## **39. Official documentation**

| Technology          | Documentation                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Symfony Security    | [Symfony Security](https://symfony.com/doc/current/security.html?utm_source=chatgpt.com)                                        |
| Symfony DTO mapping | [Symfony Controllers](https://symfony.com/doc/current/controller.html?utm_source=chatgpt.com)                                   |
| Lexik JWT           | [JWT Authentication Bundle](https://symfony.com/bundles/LexikJWTAuthenticationBundle/current/index.html?utm_source=chatgpt.com) |
| Vue.js              | [Vue.js Guide](https://vuejs.org/guide/introduction.html?utm_source=chatgpt.com)                                                |
| Vue Router          | [Vue Router Documentation](https://router.vuejs.org/?utm_source=chatgpt.com)                                                    |
| Pinia               | [Pinia Documentation](https://pinia.vuejs.org/?utm_source=chatgpt.com)                                                          |
| Axios               | [Axios Documentation](https://axios-http.com/docs/intro?utm_source=chatgpt.com)                                                 |
| Bootstrap           | [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/?utm_source=chatgpt.com)                                          |

## **Conclusion**

This application implements the complete basic CRUD workflow with JWT authentication, protected Vue routes, reusable components, centralized authentication state, Axios interceptors, Symfony DTO validation and Doctrine database operations.

For a Vue.js application communicating with a Symfony REST API, **Composition API + Pinia + Vue Router + Axios + Symfony Security + LexikJWTAuthenticationBundle** is a good architecture that avoids unnecessary complexity while remaining extensible.

**Implementation decisions and limitations:** I selected JavaScript instead of TypeScript, MySQL as the database, Bootstrap 5 for styling, and products as the example entity. All authenticated users share access to the same products. User registration, refresh tokens, pagination and server-side JWT revocation are not implemented. Logout removes the token from the frontend but does not invalidate an already issued JWT on the server. The source code has been provided as a tutorial and has not been executed or integration-tested in a running Symfony and Vue environment.
