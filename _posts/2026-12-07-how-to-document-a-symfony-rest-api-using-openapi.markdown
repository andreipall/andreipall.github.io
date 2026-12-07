---
layout: post
title:  "How to document a Symfony REST API using OpenAPI"
date:   2026-12-07 08:46:56
categories: PHP
description: How to document a Symfony REST API using OpenAPI
keywords: [Andrei Pall, blog, php, symfony, framework]
excerpt: The recommended approach for documenting an existing Symfony 8 REST API built with controllers is to use NelmioApiDocBundle together with OpenAPI PHP attributes and Swagger UI.
---
The recommended approach for documenting an existing **Symfony 8 REST API** built with controllers is to use **NelmioApiDocBundle** together with OpenAPI PHP attributes and Swagger UI.

This approach allows you to generate API documentation directly from your PHP code, without having to maintain a separate OpenAPI YAML file manually.

## **1. Understanding OpenAPI, Swagger and NelmioApiDocBundle**

| Technology         | Description                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| OpenAPI            | A standard specification for describing REST APIs.                                                             |
| Swagger UI         | An interactive web interface for displaying documentation and testing API endpoints.                           |
| Swagger-PHP        | A PHP library that generates OpenAPI specifications from PHP attributes.                                       |
| NelmioApiDocBundle | A Symfony bundle that integrates OpenAPI documentation generation with Symfony controllers, routes and models. |
| API Platform       | A more comprehensive framework for building APIs that also provides automatic OpenAPI documentation.           |

OpenAPI allows you to document:

- API endpoints and HTTP methods.
- Path and query parameters.
- Request bodies.
- Response bodies and HTTP status codes.
- Authentication and authorization requirements.
- Data models and validation constraints.
- Pagination, filtering and sorting.
- Example requests and responses.
- Error responses.

[Now, you can automatically document your API with Cloud Endpoints | Google Cloud Blog](https://images.openai.com/static-rsc-4/aTGzn2oIlthop3jiZmzyNZt2izBv0HcogS8hPKz_pirNtoZ3l-yhpMXbLDufqa0jlA_vWPpNj5EKZuptqPw7c-Qjc7RhSEJeffy9cK-lgNBUlZEz_4l2tBAJHyfujKEUi_uLiHCdp17ulzioeDBg-yNNBnPNyl5DHuM2dNfh96k?purpose=inline)

[cloud.google.com](https://cloud.google.com/blog/products/gcp/now-you-can-automatically-document-your-api-with-cloud-endpoints?utm_source=chatgpt.com)

Swagger UI allows developers to explore the API, enter parameters, submit HTTP requests and inspect responses directly from their browser.

## **2. Installing NelmioApiDocBundle**

From your Symfony project directory, execute:

```
composer require nelmio/api-doc-bundle
```

Install the dependencies required by Swagger UI if they are not already installed:

```
composer require symfony/twig-bundle symfony/asset
```

### **2.1. Configure NelmioApiDocBundle**

Edit the following file:

`config/packages/nelmio_api_doc.yaml`

```
nelmio_api_doc:
    documentation:
        info:
            title: Product Management API
            description: REST API for managing products
            version: 1.0.0

        servers:
            - url: /
              description: Current server

    areas:
        path_patterns:
            - '^/api(?!/doc(?:$|[./]))'
```

Explanation:

| Property        | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| `title`         | The name displayed in the documentation.                     |
| `description`   | General description of the API.                              |
| `version`       | Your application's API version.                              |
| `servers`       | Servers against which requests can be executed.              |
| `areas`         | Defines which routes are documented.                         |
| `path_patterns` | Includes API routes while excluding documentation endpoints. |

### **2.2. Configure Swagger UI routes**

Edit or create:

`config/routes/nelmio_api_doc.yaml`

```
app.swagger:
    path: /api/doc.json
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger

app.swagger_ui:
    path: /api/doc
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger_ui

app.swagger_yaml:
    path: /api/doc.yaml
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger_yaml
```

Symfony Flex may already have generated this configuration, in which case you only need to enable the appropriate routes.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

symfony.com+1



### **2.3. Access the documentation**

Start the Symfony development server:

```
symfony server:start
```

The following endpoints will be available:

| URL                                  | Description                |
| ------------------------------------ | -------------------------- |
| `http://localhost:8000/api/doc`      | Interactive Swagger UI     |
| `http://localhost:8000/api/doc.json` | OpenAPI JSON specification |
| `http://localhost:8000/api/doc.yaml` | OpenAPI YAML specification |

## **3. Example CRUD REST API**

For the following examples, we will document a Product Management API containing these endpoints:

**GET**

/api/products

Get all products

**GET**

/api/products/{id}

Get a product by ID

**POST**

/api/products

Create a product

**PUT**

/api/products/{id}

Update a product

**PATCH**

/api/products/{id}

Partially update a product

**DELETE**

/api/products/{id}

Delete a product

Illustration of the endpoints grouped in Swagger UI.

### **3.1. Recommended directory structure**

```
src/
├── Controller/
│   └── Api/
│       └── ProductController.php
├── Dto/
│   ├── ProductRequest.php
│   ├── ProductResponse.php
│   ├── ProductPatchRequest.php
│   └── ErrorResponse.php
├── Entity/
│   └── Product.php
├── Repository/
│   └── ProductRepository.php
└── Service/
    └── ProductService.php

config/
├── packages/
│   └── nelmio_api_doc.yaml
└── routes/
    └── nelmio_api_doc.yaml
```

I recommend using separate DTOs (Data Transfer Objects) for requests and responses instead of exposing Doctrine entities directly.

This gives you greater control over which properties are exposed and prevents internal database fields from accidentally becoming part of your public API.

## **4. Documenting DTOs using OpenAPI**

OpenAPI attributes are imported using:

```
use OpenApi\Attributes as OA;
```

### **4.1. Request DTO**

`src/Dto/ProductRequest.php`

```
<?php

namespace App\Dto;

use OpenApi\Attributes as OA;
use Symfony\Component\Validator\Constraints as Assert;

#[OA\Schema(description: 'Data required to create or update a product')]
class ProductRequest
{
    #[Assert\NotBlank]
    #[Assert\Length(max: 255)]
    #[OA\Property(
        description: 'Name of the product',
        example: 'Laptop',
        maxLength: 255
    )]
    public string $name;

    #[Assert\NotBlank]
    #[Assert\Length(max: 2000)]
    #[OA\Property(
        description: 'Product description',
        example: 'Laptop with 16 GB RAM',
        maxLength: 2000
    )]
    public string $description;

    #[Assert\Positive]
    #[OA\Property(
        description: 'Product price in EUR',
        example: 999.99,
        type: 'number',
        format: 'double'
    )]
    public float $price;

    #[Assert\PositiveOrZero]
    #[OA\Property(
        description: 'Available stock quantity',
        example: 15,
        minimum: 0
    )]
    public int $stock;
}
```

### **4.2. Response DTO**

`src/Dto/ProductResponse.php`

```
<?php

namespace App\Dto;

use OpenApi\Attributes as OA;

#[OA\Schema(description: 'Product returned by the API')]
class ProductResponse
{
    public function __construct(

        #[OA\Property(
            description: 'Unique product identifier',
            example: 1
        )]
        public int $id,

        #[OA\Property(example: 'Laptop')]
        public string $name,

        #[OA\Property(example: 'Laptop with 16 GB RAM')]
        public string $description,

        #[OA\Property(example: 999.99)]
        public float $price,

        #[OA\Property(example: 15)]
        public int $stock,

        #[OA\Property(
            type: 'string',
            format: 'date-time',
            example: '2026-12-07T10:00:00+00:00'
        )]
        public string $createdAt

    ) {
    }
}
```

Swagger UI will generate a response example similar to:

```
{
    "id": 1,
    "name": "Laptop",
    "description": "Laptop with 16 GB RAM",
    "price": 999.99,
    "stock": 15,
    "createdAt": "2026-12-07T10:00:00+00:00"
}
```

### **4.3. Understanding&#x20;**`OA\Property`

| Parameter     | Description                                              |
| ------------- | -------------------------------------------------------- |
| `description` | Explains the purpose of the property.                    |
| `example`     | Example value displayed in Swagger UI.                   |
| `type`        | Data type, such as string, integer or boolean.           |
| `format`      | Additional type information, such as email or date-time. |
| `minimum`     | Minimum numeric value.                                   |
| `maximum`     | Maximum numeric value.                                   |
| `minLength`   | Minimum string length.                                   |
| `maxLength`   | Maximum string length.                                   |
| `nullable`    | Whether null is permitted in OpenAPI 3.0.                |
| `enum`        | List of permitted values.                                |
| `default`     | Default value.                                           |
| `readOnly`    | Property intended only for responses.                    |
| `writeOnly`   | Property intended only for requests.                     |

NelmioApiDocBundle can infer many property types from PHP type declarations and Symfony metadata, so you do not need to specify every property manually.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

symfony.com



## **5. Documenting GET endpoints**

### **5.1. Documenting a GET endpoint returning one object**

`src/Controller/Api/ProductController.php`

```
<?php

namespace App\Controller\Api;

use App\Dto\ProductResponse;
use App\Repository\ProductRepository;
use Nelmio\ApiDocBundle\Attribute\Model;
use OpenApi\Attributes as OA;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Attribute\Route;

#[Route('/api/products', format: 'json')]
#[OA\Tag(name: 'Products')]
class ProductController extends AbstractController
{
    #[Route('/{id}', methods: ['GET'], requirements: ['id' => '\d+'])]

    #[OA\Get(
        summary: 'Get a product by ID',
        description: 'Returns detailed information about a product',
        operationId: 'getProduct'
    )]

    #[OA\Parameter(
        name: 'id',
        description: 'Unique product identifier',
        in: 'path',
        required: true,
        schema: new OA\Schema(
            type: 'integer',
            minimum: 1
        ),
        example: 1
    )]

    #[OA\Response(
        response: 200,
        description: 'Product found',
        content: new OA\JsonContent(
            ref: new Model(type: ProductResponse::class)
        )
    )]

    #[OA\Response(
        response: 404,
        description: 'Product not found'
    )]

    public function getProduct(
        int $id,
        ProductRepository $repository
    ): JsonResponse {
        $product = $repository->find($id);

        if (!$product) {
            return $this->json(null, 404);
        }

        return $this->json(new ProductResponse(
            id: $product->getId(),
            name: $product->getName(),
            description: $product->getDescription(),
            price: (float) $product->getPrice(),
            stock: $product->getStock(),
            createdAt: $product->getCreatedAt()->format(DATE_ATOM)
        ));
    }
}
```

### **Explanation of the attributes**

| Attribute           | Purpose                              |
| ------------------- | ------------------------------------ |
| `#[OA\Tag]`         | Groups endpoints into a category.    |
| `#[OA\Get]`         | Describes the GET operation.         |
| `#[OA\Parameter]`   | Documents an input parameter.        |
| `#[OA\Response]`    | Documents a possible HTTP response.  |
| `#[OA\JsonContent]` | Describes JSON content.              |
| `new Model()`       | Generates a schema from a PHP class. |

The `operationId` identifies the operation uniquely. It is particularly useful when generating API clients for Angular, Java or other programming languages.

### **Swagger UI result**

**GET**

**/api/products/{id}**

Get a product by ID

**Parameters**

**id** required

integer (path)

Unique product identifier

1

**Responses**

**200** Product found

```
{
    "id": 1,
    "name": "Laptop",
    "description": "Laptop with 16 GB RAM",
    "price": 999.99,
    "stock": 15,
    "createdAt": "2026-12-07T10:00:00+00:00"
}
```

**404** Product not found

### **5.2. Documenting a GET endpoint returning an array**

Add the following method to `ProductController`:

```
#[Route('', methods: ['GET'])]

#[OA\Get(
    summary: 'Get all products',
    operationId: 'getProducts'
)]

#[OA\Response(
    response: 200,
    description: 'List of products',
    content: new OA\JsonContent(
        type: 'array',
        items: new OA\Items(
            ref: new Model(type: ProductResponse::class)
        )
    )
)]

public function getProducts(
    ProductRepository $repository
): JsonResponse {
    $products = $repository->findAll();

    $result = array_map(
        fn ($product) => new ProductResponse(
            id: $product->getId(),
            name: $product->getName(),
            description: $product->getDescription(),
            price: (float) $product->getPrice(),
            stock: $product->getStock(),
            createdAt: $product->getCreatedAt()->format(DATE_ATOM)
        ),
        $products
    );

    return $this->json($result);
}
```

The important difference is:

```
content: new OA\JsonContent(
    type: 'array',
    items: new OA\Items(
        ref: new Model(type: ProductResponse::class)
    )
)
```

- `type: 'array'` specifies that the response contains a collection.
- `OA\Items` describes each element of the collection.
- `Model` references the reusable DTO schema.

## **6. Documenting query parameters**

Suppose you have the following endpoint:

```
GET /api/products?page=1&limit=20&search=laptop&sort=name&direction=asc
```

You can document its parameters as follows:

```
#[Route('', methods: ['GET'])]

#[OA\Get(summary: 'Search and filter products')]

#[OA\Parameter(
    name: 'page',
    description: 'Page number',
    in: 'query',
    required: false,
    schema: new OA\Schema(
        type: 'integer',
        default: 1,
        minimum: 1
    )
)]

#[OA\Parameter(
    name: 'limit',
    description: 'Number of products per page',
    in: 'query',
    required: false,
    schema: new OA\Schema(
        type: 'integer',
        default: 20,
        minimum: 1,
        maximum: 100
    )
)]

#[OA\Parameter(
    name: 'search',
    description: 'Search products by name',
    in: 'query',
    required: false,
    schema: new OA\Schema(type: 'string'),
    example: 'laptop'
)]

#[OA\Parameter(
    name: 'sort',
    description: 'Property used for sorting',
    in: 'query',
    schema: new OA\Schema(
        type: 'string',
        default: 'name',
        enum: ['name', 'price', 'createdAt']
    )
)]

#[OA\Parameter(
    name: 'direction',
    description: 'Sorting direction',
    in: 'query',
    schema: new OA\Schema(
        type: 'string',
        default: 'asc',
        enum: ['asc', 'desc']
    )
)]
```

These attributes can be placed above your existing controller method, replacing the simple GET collection example from section 5.2.

### **Interactive parameter preview**

**GET**

**/api/products**

**page**

integer (query)

**limit**

integer (query)

**search**

string (query)

**sort**

string (query)

name

**direction**

string (query)

asc

**Generated request URL**

/api/products?page=1&limit=20&search=laptop&sort=name&direction=asc

&#x20;Copy request URLInteractive demonstration of parameter handling. No actual API request is executed.

### **Parameter locations**

OpenAPI supports four parameter locations:

| Location | Example                |
| -------- | ---------------------- |
| `path`   | `/api/products/10`     |
| `query`  | `/api/products?page=2` |
| `header` | `X-Language: en`       |
| `cookie` | `preferences=compact`  |

Path parameters must always be required.

## **7. Documenting POST endpoints**

A POST endpoint normally receives a JSON request body and returns the newly created resource.

Add these imports to your controller:

```
use App\Dto\ProductRequest;
use App\Entity\Product;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;
```

Add the following method:

```
#[Route('', methods: ['POST'])]

#[OA\Post(
    summary: 'Create a new product',
    operationId: 'createProduct'
)]

#[OA\RequestBody(
    description: 'Product data',
    required: true,
    content: new OA\JsonContent(
        ref: new Model(type: ProductRequest::class)
    )
)]

#[OA\Response(
    response: 201,
    description: 'Product successfully created',
    content: new OA\JsonContent(
        ref: new Model(type: ProductResponse::class)
    )
)]

#[OA\Response(
    response: 400,
    description: 'Malformed request'
)]

#[OA\Response(
    response: 422,
    description: 'Validation failed'
)]

public function createProduct(
    #[MapRequestPayload] ProductRequest $request,
    EntityManagerInterface $entityManager
): JsonResponse {
    $product = new Product();

    $product->setName($request->name);
    $product->setDescription($request->description);
    $product->setPrice($request->price);
    $product->setStock($request->stock);
    $product->setCreatedAt(new \DateTimeImmutable());

    $entityManager->persist($product);
    $entityManager->flush();

    return $this->json(
        new ProductResponse(
            id: $product->getId(),
            name: $product->getName(),
            description: $product->getDescription(),
            price: (float) $product->getPrice(),
            stock: $product->getStock(),
            createdAt: $product->getCreatedAt()->format(DATE_ATOM)
        ),
        201,
        ['Location' => '/api/products/' . $product->getId()]
    );
}
```

### **Understanding&#x20;**`OA\RequestBody`

```
#[OA\RequestBody(
    description: 'Product data',
    required: true,
    content: new OA\JsonContent(
        ref: new Model(type: ProductRequest::class)
    )
)]
```

| Parameter     | Description                                     |
| ------------- | ----------------------------------------------- |
| `description` | Describes the purpose of the request body.      |
| `required`    | Specifies whether the body is mandatory.        |
| `content`     | Defines the accepted content and its structure. |
| `ref`         | References a reusable schema.                   |

Swagger UI will generate an editable JSON request body.

**POST**

**/api/products**

**Request body** required

application/json

```
{
    "name": "Laptop",
    "description": "Laptop with 16 GB RAM",
    "price": 999.99,
    "stock": 15
}
```

**Responses**

| Code | Description                  |
| ---- | ---------------------------- |
| 201  | Product successfully created |
| 400  | Malformed request            |
| 422  | Validation failed            |

## **8. Documenting PUT endpoints**

PUT is generally used to replace the writable representation of an existing resource.

```
#[Route('/{id}', methods: ['PUT'], requirements: ['id' => '\d+'])]

#[OA\Put(
    summary: 'Update an existing product',
    operationId: 'updateProduct'
)]

#[OA\Parameter(
    name: 'id',
    in: 'path',
    required: true,
    schema: new OA\Schema(type: 'integer')
)]

#[OA\RequestBody(
    required: true,
    content: new OA\JsonContent(
        ref: new Model(type: ProductRequest::class)
    )
)]

#[OA\Response(
    response: 200,
    description: 'Product successfully updated',
    content: new OA\JsonContent(
        ref: new Model(type: ProductResponse::class)
    )
)]

#[OA\Response(
    response: 404,
    description: 'Product not found'
)]

#[OA\Response(
    response: 422,
    description: 'Validation failed'
)]

public function updateProduct(
    int $id,
    #[MapRequestPayload] ProductRequest $request,
    ProductRepository $repository,
    EntityManagerInterface $entityManager
): JsonResponse {
    $product = $repository->find($id);

    if (!$product) {
        return $this->json(null, 404);
    }

    $product->setName($request->name);
    $product->setDescription($request->description);
    $product->setPrice($request->price);
    $product->setStock($request->stock);

    $entityManager->flush();

    return $this->json(new ProductResponse(
        id: $product->getId(),
        name: $product->getName(),
        description: $product->getDescription(),
        price: (float) $product->getPrice(),
        stock: $product->getStock(),
        createdAt: $product->getCreatedAt()->format(DATE_ATOM)
    ));
}
```

The request body reuses `ProductRequest` because the client must provide all writable product properties.

## **9. Documenting PATCH endpoints**

PATCH is used for partial updates. Unlike PUT, the client can send only the properties that need to change.

### **9.1. Create a separate PATCH DTO**

`src/Dto/ProductPatchRequest.php`

```
<?php

namespace App\Dto;

use OpenApi\Attributes as OA;
use Symfony\Component\Validator\Constraints as Assert;

class ProductPatchRequest
{
    #[Assert\Length(min: 1, max: 255)]
    #[OA\Property(example: 'Gaming Laptop')]
    public ?string $name = null;

    #[Assert\Length(min: 1, max: 2000)]
    #[OA\Property(example: 'Laptop with 32 GB RAM')]
    public ?string $description = null;

    #[Assert\Positive]
    #[OA\Property(example: 1299.99)]
    public ?float $price = null;

    #[Assert\PositiveOrZero]
    #[OA\Property(example: 10)]
    public ?int $stock = null;
}
```

### **9.2. Document the endpoint**

```
#[Route('/{id}', methods: ['PATCH'], requirements: ['id' => '\d+'])]

#[OA\Patch(
    summary: 'Partially update a product',
    operationId: 'patchProduct'
)]

#[OA\RequestBody(
    required: true,
    content: new OA\JsonContent(
        ref: new Model(type: ProductPatchRequest::class)
    )
)]

#[OA\Response(
    response: 200,
    description: 'Product successfully updated',
    content: new OA\JsonContent(
        ref: new Model(type: ProductResponse::class)
    )
)]

#[OA\Response(
    response: 404,
    description: 'Product not found'
)]

#[OA\Response(
    response: 422,
    description: 'Validation failed'
)]
```

Example request:

```
PATCH /api/products/1
Content-Type: application/json
```

```
{
    "price": 1299.99
}
```

In this example, the controller should update only non-null properties. Both an omitted property and an explicit null are treated as unchanged. If your API needs to distinguish between these cases, you need a different DTO or payload-mapping strategy.

### **PUT vs PATCH**

| PUT                                       | PATCH                             |
| ----------------------------------------- | --------------------------------- |
| Replaces the writable representation      | Partially updates the resource    |
| All required writable fields are supplied | Individual fields can be supplied |
| Uses `ProductRequest`                     | Uses `ProductPatchRequest`        |

## **10. Documenting DELETE endpoints**

A successful DELETE endpoint commonly returns HTTP status `204 No Content`.

```
#[Route('/{id}', methods: ['DELETE'], requirements: ['id' => '\d+'])]

#[OA\Delete(
    summary: 'Delete a product',
    operationId: 'deleteProduct'
)]

#[OA\Parameter(
    name: 'id',
    description: 'Product identifier',
    in: 'path',
    required: true,
    schema: new OA\Schema(type: 'integer')
)]

#[OA\Response(
    response: 204,
    description: 'Product successfully deleted'
)]

#[OA\Response(
    response: 404,
    description: 'Product not found'
)]

public function deleteProduct(
    int $id,
    ProductRepository $repository,
    EntityManagerInterface $entityManager
): JsonResponse {
    $product = $repository->find($id);

    if (!$product) {
        return $this->json(null, 404);
    }

    $entityManager->remove($product);
    $entityManager->flush();

    return new JsonResponse(null, 204);
}
```

Notice that the `204` response does not define `content`.

An HTTP 204 response must not contain a response body.

## **11. Documenting authentication and authorization**

OpenAPI supports several authentication mechanisms, including JWT, Bearer tokens, API keys, Basic authentication and OAuth 2.0.

### **11.1. JWT Bearer authentication**

Edit:

`config/packages/nelmio_api_doc.yaml`

```
nelmio_api_doc:
    documentation:
        info:
            title: Product Management API
            description: REST API for managing products
            version: 1.0.0

        components:
            securitySchemes:
                Bearer:
                    type: http
                    scheme: bearer
                    bearerFormat: JWT

        security:
            - Bearer: []

    areas:
        path_patterns:
            - '^/api(?!/doc(?:$|[./]))'
```

This declares Bearer authentication as the default requirement for all documented operations.

Swagger UI will display an **Authorize** button.

[Authentication | Tspec](https://images.openai.com/static-rsc-4/YVB4ke_CHectahy1kpjV7EAxJoLflQN7ocQviwAodklWWLnwQe-WzRPkFwVY2J3X4f9-IsIkUr52Jo7765MEZSf9mAA_oKJgGsthanHemWoRoi69a6uOjMjYHMAjf0KuuUNyNqLoMRieNxK5LKqYZ4-SRKeaisA5kIvea_Eopz4?purpose=inline)

[ts-spec.github.io](https://ts-spec.github.io/tspec/guide/authentication?utm_source=chatgpt.com)

After entering a token, Swagger UI includes the following header when executing protected requests:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### **11.2. Protecting individual endpoints**

Instead of defining authentication globally, you can apply it to individual methods.

```
use Nelmio\ApiDocBundle\Attribute\Security;
use Symfony\Component\Security\Http\Attribute\IsGranted;
```

```
#[Route('', methods: ['POST'])]

#[IsGranted('ROLE_ADMIN')]

#[Security(name: 'Bearer')]

#[OA\Post(
    summary: 'Create a product',
    description: 'Requires the ROLE_ADMIN role'
)]

#[OA\Response(
    response: 201,
    description: 'Product created'
)]

#[OA\Response(
    response: 401,
    description: 'Authentication required'
)]

#[OA\Response(
    response: 403,
    description: 'Insufficient permissions'
)]
```

There is an important difference between the two attributes:

| Attribute                     | Function                                  |
| ----------------------------- | ----------------------------------------- |
| `#[IsGranted('ROLE_ADMIN')]`  | Enforces authorization in Symfony.        |
| `#[Security(name: 'Bearer')]` | Documents the authentication requirement. |

**OpenAPI security configuration does not actually secure your API.** You must configure Symfony Security separately.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

symfony.com



### **11.3. Documenting public endpoints**

If you have global authentication enabled but your login endpoint is public, you can override the default requirement:

```
#[Route('/api/login', methods: ['POST'])]

#[OA\Post(
    summary: 'Authenticate a user',
    security: []
)]
```

### **11.4. API key authentication**

For APIs using an API key:

```
nelmio_api_doc:
    documentation:
        components:
            securitySchemes:
                ApiKeyAuth:
                    type: apiKey
                    in: header
                    name: X-API-Key

        security:
            - ApiKeyAuth: []
```

Swagger UI will send:

```
X-API-Key: your-api-key
```

### **11.5. HTTP Basic authentication**

```
nelmio_api_doc:
    documentation:
        components:
            securitySchemes:
                BasicAuth:
                    type: http
                    scheme: basic

        security:
            - BasicAuth: []
```

## **12. Documenting error responses**

Instead of defining only the error status code, it is recommended to document the structure of error responses.

### **12.1. Create an error DTO**

`src/Dto/ErrorResponse.php`

```
<?php

namespace App\Dto;

use OpenApi\Attributes as OA;

class ErrorResponse
{
    public function __construct(

        #[OA\Property(example: 404)]
        public int $status,

        #[OA\Property(example: 'Product not found')]
        public string $message

    ) {
    }
}
```

### **12.2. Use the error DTO**

```
#[OA\Response(
    response: 404,
    description: 'Product not found',
    content: new OA\JsonContent(
        ref: new Model(type: ErrorResponse::class)
    )
)]
```

The actual controller response must match the documented structure:

```
if (!$product) {
    return $this->json(
        new ErrorResponse(
            status: 404,
            message: 'Product not found'
        ),
        404
    );
}
```

Swagger UI will display:

```
{
    "status": 404,
    "message": "Product not found"
}
```

### **12.3. Document validation errors**

For a custom validation error format:

```
#[OA\Response(
    response: 422,
    description: 'Validation failed',
    content: new OA\JsonContent(
        properties: [
            new OA\Property(
                property: 'status',
                type: 'integer',
                example: 422
            ),
            new OA\Property(
                property: 'errors',
                type: 'array',
                items: new OA\Items(
                    type: 'object',
                    properties: [
                        new OA\Property(
                            property: 'field',
                            type: 'string',
                            example: 'name'
                        ),
                        new OA\Property(
                            property: 'message',
                            type: 'string',
                            example: 'This value should not be blank.'
                        )
                    ]
                )
            )
        ],
        type: 'object'
    )
)]
```

Generated example:

```
{
    "status": 422,
    "errors": [
        {
            "field": "name",
            "message": "This value should not be blank."
        }
    ]
}
```

This example assumes you have implemented a custom exception listener or error normalizer that produces this structure. Symfony's default validation error response may differ.

### **Common HTTP status codes**

| Status | Meaning                | Usage                             |
| ------ | ---------------------- | --------------------------------- |
| 200    | OK                     | Successful GET or update          |
| 201    | Created                | Resource successfully created     |
| 204    | No Content             | Successful deletion               |
| 400    | Bad Request            | Malformed request                 |
| 401    | Unauthorized           | Missing or invalid authentication |
| 403    | Forbidden              | Insufficient permissions          |
| 404    | Not Found              | Resource does not exist           |
| 409    | Conflict               | Duplicate or conflicting resource |
| 415    | Unsupported Media Type | Unsupported content type          |
| 422    | Unprocessable Content  | Validation errors                 |
| 429    | Too Many Requests      | Rate limit exceeded               |
| 500    | Internal Server Error  | Unexpected server error           |

## **13. Documenting paginated responses**

A paginated response usually contains both the requested records and pagination metadata.

```
{
    "items": [
        {
            "id": 1,
            "name": "Laptop",
            "description": "Laptop with 16 GB RAM",
            "price": 999.99,
            "stock": 15,
            "createdAt": "2026-12-07T10:00:00+00:00"
        }
    ],
    "page": 1,
    "limit": 20,
    "total": 125,
    "totalPages": 7
}
```

You can document this structure using nested properties:

```
#[OA\Response(
    response: 200,
    description: 'Paginated list of products',
    content: new OA\JsonContent(
        type: 'object',
        properties: [
            new OA\Property(
                property: 'items',
                type: 'array',
                items: new OA\Items(
                    ref: new Model(type: ProductResponse::class)
                )
            ),
            new OA\Property(
                property: 'page',
                type: 'integer',
                example: 1
            ),
            new OA\Property(
                property: 'limit',
                type: 'integer',
                example: 20
            ),
            new OA\Property(
                property: 'total',
                type: 'integer',
                example: 125
            ),
            new OA\Property(
                property: 'totalPages',
                type: 'integer',
                example: 7
            )
        ]
    )
)]
```

For larger projects, you should consider creating a dedicated `PaginatedProductResponse` DTO to avoid repeating the schema.

## **14. Documenting Doctrine entities using serialization groups**

You can also generate documentation directly from Doctrine entities.

For example:

```
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Serializer\Attribute\Groups;
use OpenApi\Attributes as OA;

#[ORM\Entity]
class Product
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    #[Groups(['product:read'])]
    #[OA\Property(example: 1)]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    #[Groups(['product:read', 'product:write'])]
    #[OA\Property(example: 'Laptop')]
    private string $name;

    #[ORM\Column]
    #[Groups(['product:read', 'product:write'])]
    #[OA\Property(example: 999.99)]
    private float $price;

    #[ORM\Column]
    private float $purchasePrice;

    // Getters and setters
}
```

Document the response using the `product:read` group:

```
#[OA\Response(
    response: 200,
    description: 'Product details',
    content: new OA\JsonContent(
        ref: new Model(
            type: Product::class,
            groups: ['product:read']
        )
    )
)]
```

The controller must use the same serialization group:

```
return $this->json(
    $product,
    200,
    [],
    ['groups' => ['product:read']]
);
```

The resulting response:

```
{
    "id": 1,
    "name": "Laptop",
    "price": 999.99
}
```

The `purchasePrice` property is excluded.

| Property      | Read group | Write group |
| ------------- | ---------- | ----------- |
| id            |            |             |
| name          |            |             |
| price         |            |             |
| purchasePrice |            |             |

Serialization groups are useful, but for complex APIs I prefer separate request and response DTOs because they keep the database model independent from the API contract.

## **15. Automatic documentation using Symfony 8 attributes**

One of the most useful features of NelmioApiDocBundle is its integration with Symfony's native controller attributes.

The bundle supports automatic documentation based on `MapRequestPayload`, `MapQueryParameter`, `MapQueryString` and `MapUploadedFile`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

symfony.com



### **15.1. Using&#x20;**`MapRequestPayload`

Instead of explicitly defining an `OA\RequestBody` attribute, you can write:

```
#[Route('/api/products', methods: ['POST'], format: 'json')]

#[OA\Post(summary: 'Create a product')]

#[OA\Response(
    response: 201,
    description: 'Product created',
    content: new OA\JsonContent(
        ref: new Model(type: ProductResponse::class)
    )
)]

public function createProduct(
    #[MapRequestPayload] ProductRequest $request
): JsonResponse {
    // Create the product and return its representation.
}
```

NelmioApiDocBundle can automatically generate the request body schema based on `ProductRequest`.

Symfony also handles deserialization and validation.

### **15.2. Using&#x20;**`MapQueryParameter`

```
use Symfony\Component\HttpKernel\Attribute\MapQueryParameter;
```

```
#[Route('/api/products', methods: ['GET'])]

#[OA\Get(summary: 'Get products')]

public function getProducts(
    #[MapQueryParameter] int $page = 1,
    #[MapQueryParameter] int $limit = 20,
    #[MapQueryParameter] ?string $search = null
): JsonResponse {
    // Retrieve the requested products.
}
```

The query parameters are automatically discovered.

You can customize their documentation without redefining everything:

```
#[OA\Parameter(
    name: 'page',
    in: 'query',
    description: 'Requested page number'
)]
```

### **15.3. Using&#x20;**`MapQueryString`

For endpoints with many query parameters, create a DTO.

`src/Dto/ProductFilter.php`

```
<?php

namespace App\Dto;

use OpenApi\Attributes as OA;
use Symfony\Component\Validator\Constraints as Assert;

class ProductFilter
{
    #[Assert\Positive]
    #[OA\Property(
        description: 'Requested page',
        example: 1
    )]
    public int $page = 1;

    #[Assert\Range(min: 1, max: 100)]
    #[OA\Property(
        description: 'Products per page',
        example: 20
    )]
    public int $limit = 20;

    #[OA\Property(example: 'laptop')]
    public ?string $search = null;

    #[Assert\Choice(['name', 'price', 'createdAt'])]
    #[OA\Property(
        enum: ['name', 'price', 'createdAt']
    )]
    public string $sort = 'name';

    #[Assert\Choice(['asc', 'desc'])]
    #[OA\Property(enum: ['asc', 'desc'])]
    public string $direction = 'asc';
}
```

Controller:

```
use App\Dto\ProductFilter;
use Symfony\Component\HttpKernel\Attribute\MapQueryString;
```

```
#[Route('/api/products', methods: ['GET'], format: 'json')]

#[OA\Get(summary: 'Search products')]

public function getProducts(
    #[MapQueryString(validationFailedStatusCode: 422)]
    ProductFilter $filter = new ProductFilter()
): JsonResponse {
    $page = $filter->page;
    $limit = $filter->limit;
    $search = $filter->search;
    $sort = $filter->sort;
    $direction = $filter->direction;

    // Retrieve filtered products from the repository.
}
```

This is the approach I recommend for pagination, filtering and sorting in modern Symfony applications.

**HTTP request**

GET /api/products?page=1&limit=20

**Symfony MapQueryString**

Maps and validates query parameters

**ProductFilter DTO**

PHP types + validation + OpenAPI attributes

**Controller**

Uses validated data

**NelmioApiDocBundle**

Generates OpenAPI documentation

The DTO becomes a shared definition for runtime input handling and documentation.

## **16. Documenting file uploads**

For an endpoint accepting an uploaded file, use `multipart/form-data`.

```
use Symfony\Component\HttpFoundation\File\UploadedFile;
use Symfony\Component\HttpKernel\Attribute\MapUploadedFile;
use Symfony\Component\Validator\Constraints as Assert;
```

```
#[Route('/api/products/{id}/image', methods: ['POST'])]

#[OA\Post(summary: 'Upload a product image')]

#[OA\RequestBody(
    required: true,
    content: new OA\MediaType(
        mediaType: 'multipart/form-data',
        schema: new OA\Schema(
            type: 'object',
            required: ['file'],
            properties: [
                new OA\Property(
                    property: 'file',
                    description: 'Product image',
                    type: 'string',
                    format: 'binary'
                )
            ]
        )
    )
)]

#[OA\Response(
    response: 200,
    description: 'Image successfully uploaded'
)]

#[OA\Response(
    response: 422,
    description: 'Invalid file'
)]

public function uploadImage(
    int $id,
    #[MapUploadedFile(
        new Assert\Image(maxSize: '5M')
    )]
    UploadedFile $file
): JsonResponse {
    // Verify that the product exists.
    // Store the validated file using a safe generated filename.
    // Update the product.
}
```

The important properties are:

```
type: 'string',
format: 'binary'
```

Swagger UI recognizes this as a file upload and displays a file selection input.

## **17. Documenting multiple request examples**

Sometimes you want to provide multiple examples for the same endpoint.

```
#[OA\RequestBody(
    required: true,
    content: new OA\JsonContent(
        ref: new Model(type: ProductRequest::class),
        examples: [
            new OA\Examples(
                example: 'laptop',
                summary: 'Create a laptop',
                value: [
                    'name' => 'Laptop',
                    'description' => '16 GB RAM',
                    'price' => 999.99,
                    'stock' => 10
                ]
            ),
            new OA\Examples(
                example: 'monitor',
                summary: 'Create a monitor',
                value: [
                    'name' => 'Monitor',
                    'description' => '27 inch 4K monitor',
                    'price' => 399.99,
                    'stock' => 25
                ]
            )
        ]
    )
)]
```

Swagger UI will allow the developer to select one of the examples.

**Request body examples**

Create a laptop

```
{
    "name": "Laptop",
    "description": "16 GB RAM",
    "price": 999.99,
    "stock": 10
}
```

## **18. Creating reusable response components**

If many endpoints return the same error responses, you can define them globally.

`config/packages/nelmio_api_doc.yaml`

```
nelmio_api_doc:
    documentation:
        components:
            schemas:
                ApiError:
                    type: object
                    required:
                        - status
                        - message
                    properties:
                        status:
                            type: integer
                            example: 404
                        message:
                            type: string
                            example: Resource not found

            responses:
                NotFound:
                    description: Resource not found
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/ApiError'

                Unauthorized:
                    description: Authentication required

                Forbidden:
                    description: Insufficient permissions
```

Reference these responses from your controller:

```
#[OA\Response(
    response: 404,
    ref: '#/components/responses/NotFound'
)]

#[OA\Response(
    response: 401,
    ref: '#/components/responses/Unauthorized'
)]

#[OA\Response(
    response: 403,
    ref: '#/components/responses/Forbidden'
)]
```

This reduces duplication and ensures consistency across controllers.

## **19. Grouping endpoints using tags**

You can group endpoints by functionality using `OA\Tag`.

Product controller:

```
#[OA\Tag(name: 'Products')]
class ProductController extends AbstractController
{
}
```

User controller:

```
#[OA\Tag(name: 'Users')]
class UserController extends AbstractController
{
}
```

Authentication controller:

```
#[OA\Tag(name: 'Authentication')]
class AuthController extends AbstractController
{
}
```

You can also define tag descriptions globally:

```
nelmio_api_doc:
    documentation:
        tags:
            - name: Authentication
              description: Authentication and token management

            - name: Products
              description: Product management operations

            - name: Users
              description: User management operations
```

The documentation will be organized into collapsible sections.

## **Product Management API**

Version 1.0.0 · OpenAPI documentation previewAuthentication

Products

**GET**

/api/products

**POST**

/api/products

**GET**

/api/products/{id}

**PUT**

/api/products/{id}

**DELETE**

/api/products/{id}

Users

## **20. Documenting different API versions**

For larger applications, you might have multiple versions of your API:

```
/api/v1/products
/api/v2/products
```

NelmioApiDocBundle supports multiple documentation areas.

```
nelmio_api_doc:
    documentation:
        info:
            title: Product Management API
            version: 1.0.0

    areas:
        default:
            path_patterns:
                - '^/api/v1(?:/|$)'

        v2:
            path_patterns:
                - '^/api/v2(?:/|$)'
            documentation:
                info:
                    title: Product Management API V2
                    version: 2.0.0
```

Configure separate Swagger UI routes:

```
app.swagger_ui_v1:
    path: /api/doc/v1
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger_ui
        area: default

app.swagger_ui_v2:
    path: /api/doc/v2
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger_ui
        area: v2
```

You will have separate documentation pages for each API version.

### **Marking endpoints as deprecated**

```
#[OA\Get(
    summary: 'Get products using the old API',
    description: 'Use /api/v2/products instead.',
    deprecated: true
)]
```

This informs consumers that the endpoint should no longer be used for new integrations.

## **21. Exporting OpenAPI documentation**

NelmioApiDocBundle provides a Symfony console command for exporting documentation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

symfony.com



### **Export to JSON**

```
php bin/console nelmio:apidoc:dump --format=json > openapi.json
```

### **Export to YAML**

```
php bin/console nelmio:apidoc:dump --format=yaml > openapi.yaml
```

### **Export to standalone HTML**

```
php bin/console nelmio:apidoc:dump --format=html > api.html
```

### **Export a specific documentation area**

```
php bin/console nelmio:apidoc:dump --area=v2 --format=json > openapi-v2.json
```

The generated files can be imported into Postman, Swagger Editor or OpenAPI Generator, stored in Git, or published through your CI/CD pipeline.

## **22. Generating Angular API clients from OpenAPI**

If you have a Symfony backend and an Angular frontend, OpenAPI can also be used to generate TypeScript interfaces and Angular services automatically.

First, export the Symfony documentation:

```
php bin/console nelmio:apidoc:dump --format=json > openapi.json
```

Install OpenAPI Generator in your Angular project:

```
npm install --save-dev @openapitools/openapi-generator-cli
```

Generate the Angular client:

```
npx openapi-generator-cli generate \
    -i openapi.json \
    -g typescript-angular \
    -o src/app/api
```

The generated directory will contain files similar to:

```
src/app/api/
├── api/
│   ├── products.service.ts
│   └── users.service.ts
├── model/
│   ├── productRequest.ts
│   ├── productResponse.ts
│   └── errorResponse.ts
├── api.module.ts
├── configuration.ts
└── index.ts
```

The exact names depend on your OpenAPI schema and generator configuration.

**Symfony REST API**

Controllers, DTOs and OpenAPI attributes

**openapi.json**

Generated API contract

**OpenAPI Generator**

**TypeScript models**

Typed requests and responses

**Angular services**

HTTP client methods

This is particularly useful because you do not need to manually maintain corresponding TypeScript interfaces every time you change a Symfony DTO.

## **23. Protecting Swagger UI in production**

If your API is internal, you may not want its documentation to be publicly accessible.

Configure Symfony Security:

`config/packages/security.yaml`

```
security:
    access_control:
        - { path: '^/api/doc(?:$|[./])', roles: ROLE_ADMIN }
        - { path: '^/api/login$', roles: PUBLIC_ACCESS }
        - { path: '^/api', roles: IS_AUTHENTICATED_FULLY }
```

The order matters because Symfony uses the first matching access control rule.

Your firewall must also support an appropriate authentication mechanism for accessing the documentation page in a browser. For example, a session-based administrative firewall can protect Swagger UI while a stateless JWT firewall protects the API itself.

Alternatively, you can register documentation routes only in the development environment.

`config/routes/nelmio_api_doc.yaml`

```
when@dev:
    app.swagger:
        path: /api/doc.json
        methods: GET
        defaults:
            _controller: nelmio_api_doc.controller.swagger

    app.swagger_ui:
        path: /api/doc
        methods: GET
        defaults:
            _controller: nelmio_api_doc.controller.swagger_ui
```

In this case, the documentation routes will not be registered in production.

## **24. Main OpenAPI attributes reference**

| Attribute                  | Purpose                                                  |
| -------------------------- | -------------------------------------------------------- |
| `OA\Get`                   | Documents a GET operation                                |
| `OA\Post`                  | Documents a POST operation                               |
| `OA\Put`                   | Documents a PUT operation                                |
| `OA\Patch`                 | Documents a PATCH operation                              |
| `OA\Delete`                | Documents a DELETE operation                             |
| `OA\Head`                  | Documents a HEAD operation                               |
| `OA\Options`               | Documents an OPTIONS operation                           |
| `OA\Tag`                   | Groups operations                                        |
| `OA\Parameter`             | Defines an operation parameter                           |
| `OA\RequestBody`           | Defines the request body                                 |
| `OA\Response`              | Defines an HTTP response                                 |
| `OA\JsonContent`           | Defines JSON content                                     |
| `OA\XmlContent`            | Defines XML content                                      |
| `OA\MediaType`             | Defines a content media type                             |
| `OA\Schema`                | Defines a data structure                                 |
| `OA\Property`              | Defines an object property                               |
| `OA\Items`                 | Defines array elements                                   |
| `OA\Examples`              | Defines named examples                                   |
| `OA\Header`                | Defines a response header                                |
| `OA\SecurityScheme`        | Defines an authentication scheme                         |
| `OA\ExternalDocumentation` | References external documentation                        |
| `OA\Server`                | Defines an API server                                    |
| `Model`                    | Nelmio attribute for generating schemas from PHP classes |
| `Security`                 | Nelmio attribute for documenting security requirements   |

## **25. Recommended approach for Symfony 8**

There are three main approaches to documenting Symfony REST APIs.

| Feature                         | Nelmio + attributes | Manual OpenAPI YAML | API Platform            |
| ------------------------------- | ------------------- | ------------------- | ----------------------- |
| Existing Symfony controllers    | Excellent           | Supported           | Possible                |
| Automatic schema generation     | Yes                 | No                  | Yes                     |
| Symfony Validator integration   | Yes                 | Manual              | Yes                     |
| Doctrine integration            | Yes                 | Manual              | Yes                     |
| Swagger UI                      | Yes                 | Separate setup      | Yes                     |
| Automatic CRUD implementation   | No                  | No                  | Yes                     |
| Control over controller logic   | High                | High                | Customizable            |
| Documentation maintenance       | Low to medium       | High                | Low                     |
| Suitable for existing REST APIs | Excellent           | Good                | Depends on architecture |

For a traditional Symfony 8 REST API, I recommend the following combination:

- **NelmioApiDocBundle** for OpenAPI documentation generation.
- **Swagger UI** for interactive API documentation and testing.
- **PHP attributes** instead of legacy PHPDoc annotations.
- **Request and response DTOs** for defining API contracts.
- **Symfony Validator** for runtime validation.
- **MapRequestPayload and MapQueryString** for automatic request mapping and documentation.
- **Reusable response schemas** for error handling.
- **OpenAPI Generator** for generating Angular or other API clients.

The most important principle is to avoid duplicating information that Symfony can already infer from routes, PHP types, validation constraints and DTOs. Use explicit OpenAPI attributes primarily to enrich that information with descriptions, examples, response codes and additional API contract details.

The examples above assume a controller-based Symfony 8 application using Doctrine ORM and modern NelmioApiDocBundle attributes. They are illustrative code snippets rather than a complete, executed Symfony project. The Product entity, repository, authentication implementation and custom error handling need to match your actual application.

## **26. Official documentation**

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

[NelmioApiDocBundle documentation](https://symfony.com/bundles/NelmioApiDocBundle/current/index.html?utm_source=chatgpt.com)

Installation, configuration and model documentation

[image](https://www.google.com/s2/favicons?domain=https://symfony.com\&sz=32)

[Symfony attributes integration](https://symfony.com/bundles/NelmioApiDocBundle/current/symfony_attributes.html?utm_source=chatgpt.com)

Automatic documentation using Symfony request mapping

[image](https://www.google.com/s2/favicons?domain=https://zircote.github.io\&sz=32)

[Swagger-PHP attribute reference](https://zircote.github.io/swagger-php/reference/attributes.html?utm_source=chatgpt.com)

Complete OpenAPI PHP attribute reference

[image](https://www.google.com/s2/favicons?domain=https://spec.openapis.org\&sz=32)

[OpenAPI Specification](https://spec.openapis.org/oas/latest.html?utm_source=chatgpt.com)

Official specification and schema definitions

[image](https://www.google.com/s2/favicons?domain=https://openapi-generator.tech\&sz=32)

[OpenAPI Generator](https://openapi-generator.tech/docs/generators/typescript-angular/?utm_source=chatgpt.com)

Generating Angular API clients from OpenAPI specifications
