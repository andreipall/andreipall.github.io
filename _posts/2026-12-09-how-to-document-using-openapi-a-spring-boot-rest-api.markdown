---
layout: post
title:  "How to document using OpenAPI a Spring Boot REST API"
date:   2026-12-09 05:46:56
categories: Java
description: How to document using OpenAPI a Spring Boot REST API
keywords: [Andrei Pall, blog, mvc, maven, java, spring, framework]
excerpt: The recommended way to document a Spring Boot REST API using OpenAPI 3 is with the Springdoc OpenAPI library (springdoc-openapi).
---
The recommended way to document a **Spring Boot REST API using OpenAPI 3** is with the **Springdoc OpenAPI** library (`springdoc-openapi`).

Springdoc automatically generates API documentation by analyzing your REST controllers, request mappings, DTOs, validation annotations and response types. It also integrates Swagger UI, which allows developers to explore and test API endpoints directly from a browser.

In this tutorial, we will cover:

- Installing and configuring Springdoc OpenAPI.
- Configuring global API information.
- Documenting REST controllers and endpoints.
- Documenting request parameters and request bodies.
- Documenting DTOs and validation constraints.
- Documenting HTTP responses and exceptions.
- Configuring JWT authentication in Swagger UI.
- Grouping API endpoints.
- Exporting OpenAPI documentation.

## **1. OpenAPI vs Swagger vs Springdoc**

These three technologies are related but serve different purposes.

| Technology          | Description                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------- |
| OpenAPI             | Standard specification for describing REST APIs in JSON or YAML.                               |
| Swagger UI          | Interactive web interface for displaying and testing OpenAPI-documented APIs.                  |
| Springdoc OpenAPI   | Java library that automatically generates OpenAPI documentation from Spring Boot applications. |
| Swagger annotations | Java annotations used to customize API documentation.                                          |

## **2. Install Springdoc OpenAPI**

### **Maven — pom.xml**

For Spring Boot 4.1 or 4.2:

```
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.2.1</version>
</dependency>
```

Choose the appropriate version depending on your Spring Boot version:

| Spring Boot | Springdoc OpenAPI |
| ----------- | ----------------- |
| 4.2.x       | 3.2.1             |
| 4.1.x       | 3.1.x – 3.2.x     |
| 4.0.x       | 3.0.x             |
| 3.5.x       | 2.8.x – 2.10.x    |
| 3.4.x       | 2.7.x – 2.8.x     |
| 3.3.x       | 2.6.x             |
| 3.2.x       | 2.3.x – 2.5.x     |
| 3.1.x       | 2.2.x             |
| 3.0.x       | 2.0.x – 2.1.x     |

These versions follow the official Springdoc compatibility matrix.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://springdoc.org\&sz=32)

springdoc-openapi+1



### **Gradle**

```
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1'
```

### **Accessing the documentation**

After starting your Spring Boot application, the following endpoints become available:

| URL                                                                                              | Description  |
| ------------------------------------------------------------------------------------------------ | ------------ |
| [localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html?utm_source=chatgpt.com)   | Swagger UI   |
| [localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs?utm_source=chatgpt.com)           | OpenAPI JSON |
| [localhost:8080/v3/api-docs.yaml](http://localhost:8080/v3/api-docs.yaml?utm_source=chatgpt.com) | OpenAPI YAML |

No additional configuration is required for basic documentation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://springdoc.org\&sz=32)

springdoc-openapi



Swagger UI looks similar to this:

[Documenting a SpringBoot REST API with OpenAPI 3 | codersite](https://images.openai.com/static-rsc-4/pVEyQe_S09RwwZaN73pM5qCFu5APdPwG0yPUMlAzMhNTS99gbUvZM7qGSpuRUuiUI8400QH2MK5klfobLOB7uO5U43VHgc3qdSxEqqyBP-UFZf63Kj3VloIid1kww-wnTuE0LWsUg0mQ6bY6RCv81hI7d3DJ_EKA8i-3jPgAh-k?purpose=inline)

[codersite.dev](https://codersite.dev/documenting-rest-api-openapi3/?utm_source=chatgpt.com)

## **3. Recommended project structure**

For this tutorial, I will use a product management REST API with CRUD operations, Spring MVC, Maven and DTOs.

```
src/main/java/com/example/demo/
├── config/
│   ├── OpenApiConfig.java
│   └── SecurityConfig.java
├── controller/
│   └── ProductController.java
├── dto/
│   ├── ProductRequest.java
│   ├── ProductResponse.java
│   └── ErrorResponse.java
├── entity/
│   └── Product.java
├── exception/
│   ├── ProductNotFoundException.java
│   └── GlobalExceptionHandler.java
├── repository/
│   └── ProductRepository.java
├── service/
│   └── ProductService.java
└── DemoApplication.java
```

The examples focus on API documentation. The repository, entity and service implementations are assumed to already exist.

## **4. Configure global API information**

You can customize the API title, description, version, contact information, license and available servers.

### **OpenApiConfig.java**

```
package com.example.demo.config;

import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.info.Contact;
import io.swagger.v3.oas.annotations.info.Info;
import io.swagger.v3.oas.annotations.info.License;
import io.swagger.v3.oas.annotations.servers.Server;

import org.springframework.context.annotation.Configuration;

@Configuration
@OpenAPIDefinition(
    info = @Info(
        title = "Product Management API",
        version = "1.0.0",
        description = """
            REST API for managing products.

            This API provides operations for:
            - Creating products
            - Retrieving products
            - Updating products
            - Deleting products
            """,
        contact = @Contact(
            name = "Development Team",
            email = "support@example.com",
            url = "https://example.com"
        ),
        license = @License(
            name = "Apache 2.0",
            url = "https://www.apache.org/licenses/LICENSE-2.0"
        )
    ),
    servers = {
        @Server(
            url = "http://localhost:8080",
            description = "Development server"
        ),
        @Server(
            url = "https://api.example.com",
            description = "Production server"
        )
    }
)
public class OpenApiConfig {
}
```

### **Annotation explanations**

| Annotation           | Description                                     |
| -------------------- | ----------------------------------------------- |
| `@OpenAPIDefinition` | Defines global OpenAPI metadata.                |
| `@Info`              | Defines the API title, version and description. |
| `@Contact`           | Provides contact information.                   |
| `@License`           | Specifies the API license.                      |
| `@Server`            | Defines an available API server.                |

The result in Swagger UI will look approximately like this:

# **Product Management API**

1.0.0

OAS 3.1

REST API for managing products.

This API provides operations for creating, retrieving, updating and deleting products.

Development Team · Apache 2.0

Servershttp\://localhost:8080 - Development server

Illustrative Swagger UI preview

## **5. Document REST controllers using @Tag**

The `@Tag` annotation groups related endpoints under a common name and description.

```
package com.example.demo.controller;

import io.swagger.v3.oas.annotations.tags.Tag;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/products")
@Tag(
    name = "Products",
    description = "Operations for managing products"
)
public class ProductController {

}
```

For example, if you have multiple controllers, Swagger UI can organize them into groups such as Products, Categories, Users and Authentication.

## **6. Document endpoints using @Operation**

The `@Operation` annotation describes an individual REST endpoint.

```
@GetMapping
@Operation(
    summary = "Get all products",
    description = "Returns a list containing all available products.",
    operationId = "getAllProducts"
)
public List<ProductResponse> getAllProducts() {
    return productService.findAll();
}
```

| Property      | Description                                    |
| ------------- | ---------------------------------------------- |
| `summary`     | Short description of the endpoint.             |
| `description` | Detailed explanation of its behavior.          |
| `operationId` | Unique identifier for the operation.           |
| `tags`        | Groups to which the operation belongs.         |
| `deprecated`  | Indicates whether the operation is deprecated. |
| `security`    | Authentication requirements.                   |
| `hidden`      | Hides the operation from documentation.        |

The `operationId` is particularly useful when generating TypeScript or Java API clients automatically.

## **7. Document DTOs using @Schema**

The `@Schema` annotation documents Java classes, records and fields.

### **ProductRequest.java**

```
package com.example.demo.dto;

import java.math.BigDecimal;

import io.swagger.v3.oas.annotations.media.Schema;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

@Schema(description = "Data required to create or update a product")
public record ProductRequest(

    @NotBlank
    @Size(min = 2, max = 100)
    @Schema(
        description = "Name of the product",
        example = "Laptop",
        requiredMode = Schema.RequiredMode.REQUIRED
    )
    String name,

    @Size(max = 500)
    @Schema(
        description = "Detailed product description",
        example = "Laptop with 16 GB RAM and 512 GB SSD"
    )
    String description,

    @NotNull
    @DecimalMin("0.01")
    @Schema(
        description = "Product price in EUR",
        example = "999.99",
        requiredMode = Schema.RequiredMode.REQUIRED
    )
    BigDecimal price

) {
}
```

### **ProductResponse.java**

```
package com.example.demo.dto;

import java.math.BigDecimal;

import io.swagger.v3.oas.annotations.media.Schema;

@Schema(description = "Product returned by the API")
public record ProductResponse(

    @Schema(
        description = "Unique product identifier",
        example = "1",
        accessMode = Schema.AccessMode.READ_ONLY
    )
    Long id,

    @Schema(
        description = "Product name",
        example = "Laptop"
    )
    String name,

    @Schema(
        description = "Product description",
        example = "Laptop with 16 GB RAM"
    )
    String description,

    @Schema(
        description = "Product price in EUR",
        example = "999.99"
    )
    BigDecimal price

) {
}
```

### **Common @Schema properties**

| Property          | Description                                        |
| ----------------- | -------------------------------------------------- |
| `description`     | Explains the field.                                |
| `example`         | Provides an example value.                         |
| `type`            | Overrides the inferred data type.                  |
| `format`          | Specifies a format such as `date-time` or `email`. |
| `minimum`         | Minimum numeric value.                             |
| `maximum`         | Maximum numeric value.                             |
| `minLength`       | Minimum string length.                             |
| `maxLength`       | Maximum string length.                             |
| `allowableValues` | Specifies permitted values.                        |
| `defaultValue`    | Documents a default value.                         |
| `requiredMode`    | Specifies whether the field is required.           |
| `accessMode`      | Read-only or write-only access.                    |
| `hidden`          | Excludes the field from documentation.             |
| `implementation`  | Specifies the Java class representing the schema.  |

### **Validation annotations**

Springdoc can automatically detect common Jakarta Bean Validation constraints.

| Validation annotation       | OpenAPI representation                 |
| --------------------------- | -------------------------------------- |
| `@NotNull`                  | Required property                      |
| `@NotBlank`                 | Required string                        |
| `@Size(min = 2, max = 100)` | Minimum and maximum length for strings |
| `@Min(1)`                   | Minimum value                          |
| `@Max(100)`                 | Maximum value                          |
| `@DecimalMin("0.01")`       | Minimum decimal value                  |
| `@Pattern`                  | Regular expression pattern             |
| `@Email`                    | Email format                           |

You should use Jakarta Validation for actual validation and `@Schema` for documentation. The documentation annotations do not enforce validation themselves.

If necessary, add the validation dependency:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

## **8. Document path variables using @Parameter**

The `@Parameter` annotation documents path variables, query parameters, headers and cookies.

```
@GetMapping("/{id}")
@Operation(
    summary = "Get product by ID",
    description = "Returns a single product using its unique identifier."
)
public ProductResponse getProductById(

    @Parameter(
        description = "Unique identifier of the product",
        example = "1",
        required = true
    )
    @PathVariable("id") Long id

) {
    return productService.findById(id);
}
```

Example request:

```
GET /api/products/1
```

Example response:

```
{
    "id": 1,
    "name": "Laptop",
    "description": "Laptop with 16 GB RAM",
    "price": 999.99
}
```

## **9. Document query parameters**

For example, suppose you have an endpoint that searches products by name and supports pagination.

```
@GetMapping("/search")
@Operation(
    summary = "Search products",
    description = "Searches products by name with pagination."
)
public List<ProductResponse> searchProducts(

    @Parameter(
        description = "Product name or partial name",
        example = "Laptop"
    )
    @RequestParam(required = false) String name,

    @Parameter(
        description = "Page number, starting from zero",
        example = "0"
    )
    @RequestParam(defaultValue = "0") int page,

    @Parameter(
        description = "Number of products per page",
        example = "10"
    )
    @RequestParam(defaultValue = "10") int size

) {
    return productService.search(name, page, size);
}
```

Swagger UI will generate a parameter form similar to this:

**GET**

**/api/products/search**

Parameters

**name**

string (query)

Product name or partial name

**page**

integer (query)

Page number

**size**

integer (query)

Number of products per page

Generated request URL

/api/products/search?name=Laptop&page=0&size=10

&#x20;Copy request URLInteractive demonstration — does not send an actual HTTP request.

## **10. Document request bodies using @RequestBody**

There are two different `@RequestBody` annotations:

```
org.springframework.web.bind.annotation.RequestBody
```

Used by Spring to deserialize the HTTP request body.

```
io.swagger.v3.oas.annotations.parameters.RequestBody
```

Used by OpenAPI to document the HTTP request body.

You can use both annotations together.

```
@PostMapping
@Operation(
    summary = "Create a product",
    description = "Creates a new product using the provided data."
)
@io.swagger.v3.oas.annotations.parameters.RequestBody(
    description = "Product information",
    required = true,
    content = @Content(
        mediaType = "application/json",
        schema = @Schema(
            implementation = ProductRequest.class
        ),
        examples = @ExampleObject(
            name = "Laptop example",
            value = """
                {
                    "name": "Laptop",
                    "description": "Laptop with 16 GB RAM",
                    "price": 999.99
                }
                """
        )
    )
)
public ResponseEntity<ProductResponse> createProduct(
    @Valid @RequestBody ProductRequest request
) {
    ProductResponse product = productService.create(request);

    return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(product);
}
```

Required OpenAPI imports:

```
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.media.ExampleObject;
```

### **Providing multiple request examples**

You can provide several examples for the same endpoint.

```
@io.swagger.v3.oas.annotations.parameters.RequestBody(
    required = true,
    content = @Content(
        mediaType = "application/json",
        schema = @Schema(
            implementation = ProductRequest.class
        ),
        examples = {
            @ExampleObject(
                name = "Laptop",
                summary = "Create a laptop",
                value = """
                    {
                        "name": "Laptop",
                        "description": "16 GB RAM",
                        "price": 999.99
                    }
                    """
            ),
            @ExampleObject(
                name = "Monitor",
                summary = "Create a monitor",
                value = """
                    {
                        "name": "Monitor",
                        "description": "27-inch 4K monitor",
                        "price": 349.99
                    }
                    """
            )
        }
    )
)
```

Swagger UI allows developers to select which example they want to use.

## **11. Document HTTP responses using @ApiResponse**

The `@ApiResponse` annotation describes a possible HTTP response, including its status code, description, content type and schema.

```
@GetMapping("/{id}")
@Operation(
    summary = "Get product by ID",
    description = "Retrieves a product using its unique identifier."
)
@ApiResponses({
    @ApiResponse(
        responseCode = "200",
        description = "Product found",
        content = @Content(
            mediaType = "application/json",
            schema = @Schema(
                implementation = ProductResponse.class
            )
        )
    ),
    @ApiResponse(
        responseCode = "404",
        description = "Product not found",
        content = @Content(
            mediaType = "application/json",
            schema = @Schema(
                implementation = ErrorResponse.class
            )
        )
    )
})
public ProductResponse getProductById(
    @PathVariable("id") Long id
) {
    return productService.findById(id);
}
```

### **Documenting an array response**

When an endpoint returns a collection, you can use `@ArraySchema`.

```
@ApiResponse(
    responseCode = "200",
    description = "Products retrieved successfully",
    content = @Content(
        mediaType = "application/json",
        array = @ArraySchema(
            schema = @Schema(
                implementation = ProductResponse.class
            )
        )
    )
)
```

### **Documenting a response without a body**

For example, a successful DELETE operation:

```
@ApiResponse(
    responseCode = "204",
    description = "Product deleted successfully",
    content = @Content
)
```

### **Common HTTP response codes**

| Status code | Description           |
| ----------- | --------------------- |
| 200         | OK                    |
| 201         | Created               |
| 204         | No Content            |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 409         | Conflict              |
| 422         | Unprocessable Content |
| 500         | Internal Server Error |

Only document response codes that your endpoint can actually return.

## **12. Document exceptions and error responses**

A good REST API should provide consistent error responses.

### **ErrorResponse.java**

```
package com.example.demo.dto;

import java.time.Instant;

import io.swagger.v3.oas.annotations.media.Schema;

@Schema(description = "Standard API error response")
public record ErrorResponse(

    @Schema(
        description = "Time when the error occurred",
        example = "2026-12-09T08:30:00Z"
    )
    Instant timestamp,

    @Schema(
        description = "HTTP status code",
        example = "404"
    )
    int status,

    @Schema(
        description = "Error description",
        example = "Product with ID 1 was not found"
    )
    String message,

    @Schema(
        description = "Request path",
        example = "/api/products/1"
    )
    String path

) {
}
```

### **ProductNotFoundException.java**

```
package com.example.demo.exception;

public class ProductNotFoundException extends RuntimeException {

    public ProductNotFoundException(Long id) {
        super("Product with ID " + id + " was not found");
    }
}
```

### **GlobalExceptionHandler.java**

```
package com.example.demo.exception;

import java.time.Instant;

import com.example.demo.dto.ErrorResponse;

import jakarta.servlet.http.HttpServletRequest;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.bind.MethodArgumentNotValidException;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleProductNotFound(
        ProductNotFoundException exception,
        HttpServletRequest request
    ) {
        ErrorResponse error = new ErrorResponse(
            Instant.now(),
            404,
            exception.getMessage(),
            request.getRequestURI()
        );

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(error);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
        MethodArgumentNotValidException exception,
        HttpServletRequest request
    ) {
        ErrorResponse error = new ErrorResponse(
            Instant.now(),
            400,
            "Request validation failed",
            request.getRequestURI()
        );

        return ResponseEntity
            .badRequest()
            .body(error);
    }
}
```

Example error response:

```
{
    "timestamp": "2026-12-09T08:30:00Z",
    "status": 404,
    "message": "Product with ID 1 was not found",
    "path": "/api/products/1"
}
```

The error response can then be referenced from multiple `@ApiResponse` annotations.

## **13. Complete documented CRUD REST controller**

The following example combines the annotations discussed above into a single REST controller.

### **ProductController.java**

```
package com.example.demo.controller;

import java.net.URI;
import java.util.List;

import com.example.demo.dto.ErrorResponse;
import com.example.demo.dto.ProductRequest;
import com.example.demo.dto.ProductResponse;
import com.example.demo.service.ProductService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.media.ArraySchema;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.tags.Tag;

import jakarta.validation.Valid;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/products")
@Tag(
    name = "Products",
    description = "Operations for managing products"
)
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    // GET ALL PRODUCTS

    @GetMapping
    @Operation(
        summary = "Get all products",
        description = "Returns all available products.",
        operationId = "getAllProducts"
    )
    @ApiResponse(
        responseCode = "200",
        description = "Products retrieved successfully",
        content = @Content(
            mediaType = "application/json",
            array = @ArraySchema(
                schema = @Schema(
                    implementation = ProductResponse.class
                )
            )
        )
    )
    public List<ProductResponse> getAllProducts() {
        return productService.findAll();
    }

    // GET PRODUCT BY ID

    @GetMapping("/{id}")
    @Operation(
        summary = "Get product by ID",
        description = "Returns a product by its unique identifier.",
        operationId = "getProductById"
    )
    @ApiResponses({
        @ApiResponse(
            responseCode = "200",
            description = "Product found",
            content = @Content(
                schema = @Schema(
                    implementation = ProductResponse.class
                )
            )
        ),
        @ApiResponse(
            responseCode = "404",
            description = "Product not found",
            content = @Content(
                schema = @Schema(
                    implementation = ErrorResponse.class
                )
            )
        )
    })
    public ProductResponse getProductById(
        @Parameter(
            description = "Product ID",
            example = "1"
        )
        @PathVariable("id") Long id
    ) {
        return productService.findById(id);
    }

    // CREATE PRODUCT

    @PostMapping
    @Operation(
        summary = "Create a product",
        description = "Creates a new product.",
        operationId = "createProduct"
    )
    @ApiResponses({
        @ApiResponse(
            responseCode = "201",
            description = "Product created successfully",
            content = @Content(
                schema = @Schema(
                    implementation = ProductResponse.class
                )
            )
        ),
        @ApiResponse(
            responseCode = "400",
            description = "Invalid product data",
            content = @Content(
                schema = @Schema(
                    implementation = ErrorResponse.class
                )
            )
        )
    })
    public ResponseEntity<ProductResponse> createProduct(
        @Valid @RequestBody ProductRequest request
    ) {
        ProductResponse product = productService.create(request);

        return ResponseEntity
            .created(URI.create("/api/products/" + product.id()))
            .body(product);
    }

    // UPDATE PRODUCT

    @PutMapping("/{id}")
    @Operation(
        summary = "Update a product",
        description = "Updates an existing product.",
        operationId = "updateProduct"
    )
    @ApiResponses({
        @ApiResponse(
            responseCode = "200",
            description = "Product updated successfully",
            content = @Content(
                schema = @Schema(
                    implementation = ProductResponse.class
                )
            )
        ),
        @ApiResponse(
            responseCode = "400",
            description = "Invalid product data",
            content = @Content(
                schema = @Schema(
                    implementation = ErrorResponse.class
                )
            )
        ),
        @ApiResponse(
            responseCode = "404",
            description = "Product not found",
            content = @Content(
                schema = @Schema(
                    implementation = ErrorResponse.class
                )
            )
        )
    })
    public ProductResponse updateProduct(
        @Parameter(
            description = "Product ID",
            example = "1"
        )
        @PathVariable("id") Long id,

        @Valid @RequestBody ProductRequest request
    ) {
        return productService.update(id, request);
    }

    // DELETE PRODUCT

    @DeleteMapping("/{id}")
    @Operation(
        summary = "Delete a product",
        description = "Permanently deletes an existing product.",
        operationId = "deleteProduct"
    )
    @ApiResponses({
        @ApiResponse(
            responseCode = "204",
            description = "Product deleted successfully",
            content = @Content
        ),
        @ApiResponse(
            responseCode = "404",
            description = "Product not found",
            content = @Content(
                schema = @Schema(
                    implementation = ErrorResponse.class
                )
            )
        )
    })
    public ResponseEntity<Void> deleteProduct(
        @Parameter(
            description = "Product ID",
            example = "1"
        )
        @PathVariable("id") Long id
    ) {
        productService.delete(id);

        return ResponseEntity.noContent().build();
    }
}
```

### **Result in Swagger UI**

The following is an interactive illustration of how the documented endpoints will be organized. Click an endpoint to expand its details.

## **Products**

Operations for managing products

GET/api/productsGet all products

GET/api/products/{id}Get product by ID

POST/api/productsCreate a product

PUT/api/products/{id}Update a product

DELETE/api/products/{id}Delete a product

## **14. Document JWT authentication**

If your Spring Boot REST API is protected using JWT, you can configure Swagger UI to send the JWT token in the `Authorization` header.

### **Add @SecurityScheme to OpenApiConfig.java**

```
package com.example.demo.config;

import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.info.Info;
import io.swagger.v3.oas.annotations.enums.SecuritySchemeType;
import io.swagger.v3.oas.annotations.security.SecurityScheme;
import io.swagger.v3.oas.annotations.security.SecurityRequirement;

import org.springframework.context.annotation.Configuration;

@Configuration
@OpenAPIDefinition(
    info = @Info(
        title = "Product Management API",
        version = "1.0.0",
        description = "JWT-protected REST API"
    ),
    security = {
        @SecurityRequirement(name = "bearerAuth")
    }
)
@SecurityScheme(
    name = "bearerAuth",
    description = "Enter a valid JWT access token",
    type = SecuritySchemeType.HTTP,
    scheme = "bearer",
    bearerFormat = "JWT"
)
public class OpenApiConfig {
}
```

### **Explanation**

| Property               | Description                               |
| ---------------------- | ----------------------------------------- |
| `name`                 | Identifier of the security scheme.        |
| `type`                 | Authentication mechanism.                 |
| `scheme`               | HTTP authentication scheme.               |
| `bearerFormat`         | Indicates that the bearer token is a JWT. |
| `@SecurityRequirement` | Declares that authentication is required. |

The configuration above applies the authentication requirement globally.

### **Protect only specific controllers**

Alternatively, remove the global `security` property and annotate individual controllers.

```
@RestController
@RequestMapping("/api/products")
@SecurityRequirement(name = "bearerAuth")
public class ProductController {

}
```

You can also annotate individual methods.

```
@DeleteMapping("/{id}")
@Operation(
    summary = "Delete a product",
    security = {
        @SecurityRequirement(name = "bearerAuth")
    }
)
public ResponseEntity<Void> deleteProduct(
    @PathVariable("id") Long id
) {
    productService.delete(id);

    return ResponseEntity.noContent().build();
}
```

### **Exclude a public endpoint from global authentication documentation**

For example, the login endpoint:

```
@PostMapping("/login")
@Operation(summary = "Authenticate user")
@io.swagger.v3.oas.annotations.security.SecurityRequirements()
public TokenResponse login(
    @RequestBody LoginRequest request
) {
    return authService.login(request);
}
```

### **Authenticate using Swagger UI**

[Simplifying API documentation in Spring Boot with OpenAPI generation | by Aleksey Tumbaev | Medium](https://images.openai.com/static-rsc-4/7x4wdHaDJESN176EP_Qg7eHaZFtfKzV-6vht_Ss1X00bgbSdPeEqcSXyb7d31Dt5zG_8ogYWfW-AFvIwMJsNWrihKQ5B5vPp33BceF-nQfYylqdPX43zDQsqTuWryIDP-vrgQsdz0xz0MpJRr_vFVicKO7rZS3Jmw5lfVZ1iC2g?purpose=inline)

[medium.com](https://medium.com/%40aleksey-tumbaev/simplifying-api-documentation-in-spring-boot-with-openapi-generation-5b8fe1a9f4fc?utm_source=chatgpt.com)

Open Swagger UI, click **Authorize**, enter your JWT access token without the `Bearer` prefix and confirm.

Swagger UI will automatically add the following header to requests requiring that security scheme:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

**Important:** OpenAPI security annotations only document authentication. They do not actually secure the endpoints. Spring Security is responsible for enforcing authentication and authorization.

## **15. Configure Spring Security to allow Swagger UI**

If you use Spring Security, you may receive HTTP 401 or 403 when opening Swagger UI.

You need to permit access to the documentation endpoints in your security configuration.

The following example assumes that you are using Spring Security's OAuth2 Resource Server with JWT authentication.

```
package com.example.demo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
        HttpSecurity http
    ) throws Exception {

        http
            .csrf(AbstractHttpConfigurer::disable)

            .sessionManagement(session -> session
                .sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS
                )
            )

            .authorizeHttpRequests(auth -> auth

                .requestMatchers(
                    "/swagger-ui.html",
                    "/swagger-ui/**",
                    "/v3/api-docs",
                    "/v3/api-docs/**",
                    "/v3/api-docs.yaml"
                ).permitAll()

                .requestMatchers("/api/auth/login")
                    .permitAll()

                .anyRequest()
                    .authenticated()
            )

            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(Customizer.withDefaults())
            );

        return http.build();
    }
}
```

This example requires an appropriately configured JWT decoder or issuer and the OAuth2 Resource Server dependency.

If you already have a custom JWT authentication filter, you only need to adapt your existing security configuration. Also ensure that your custom filter does not reject documentation requests.

Disabling CSRF in this example assumes a stateless API using bearer tokens in authorization headers, not cookie-based authentication.

## **16. Document pagination using @ParameterObject**

If you use Spring Data JPA, you can document the `Pageable` parameter using `@ParameterObject`.

```
import org.springdoc.core.annotations.ParameterObject;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
```

```
@GetMapping("/paginated")
@Operation(
    summary = "Get paginated products",
    description = "Returns products with pagination and sorting."
)
public Page<ProductResponse> getPaginatedProducts(

    @ParameterObject
    @PageableDefault(
        size = 20,
        sort = "name"
    )
    Pageable pageable

) {
    return productService.findAll(pageable);
}
```

Springdoc generates documentation for the pagination parameters.

| Parameter | Example    | Description                 |
| --------- | ---------- | --------------------------- |
| `page`    | `0`        | Zero-based page number      |
| `size`    | `20`       | Number of results per page  |
| `sort`    | `name,asc` | Sorting field and direction |

Example request:

```
GET /api/products/paginated?page=0&size=20&sort=name,asc
```

For a public API, consider returning your own pagination DTO rather than directly exposing Spring Data's `Page` serialization structure, which may change between versions.

## **17. Group API endpoints**

For larger applications, you can create separate documentation groups using `GroupedOpenApi`.

```
package com.example.demo.config;

import org.springdoc.core.models.GroupedOpenApi;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiGroupConfig {

    @Bean
    public GroupedOpenApi productsApi() {
        return GroupedOpenApi.builder()
            .group("products")
            .pathsToMatch(
                "/api/products",
                "/api/products/**"
            )
            .build();
    }

    @Bean
    public GroupedOpenApi usersApi() {
        return GroupedOpenApi.builder()
            .group("users")
            .pathsToMatch(
                "/api/users",
                "/api/users/**"
            )
            .build();
    }

    @Bean
    public GroupedOpenApi authenticationApi() {
        return GroupedOpenApi.builder()
            .group("authentication")
            .pathsToMatch("/api/auth/**")
            .build();
    }
}
```

Each group will have its own OpenAPI specification.

| Group          | Documentation URL             |
| -------------- | ----------------------------- |
| Products       | `/v3/api-docs/products`       |
| Users          | `/v3/api-docs/users`          |
| Authentication | `/v3/api-docs/authentication` |

Swagger UI will display a dropdown for selecting the documentation group.

You can also group endpoints by Java package:

```
@Bean
public GroupedOpenApi adminApi() {
    return GroupedOpenApi.builder()
        .group("admin")
        .packagesToScan(
            "com.example.demo.controller.admin"
        )
        .build();
}
```

## **18. Hide endpoints from documentation**

### **Hide an individual endpoint**

```
@GetMapping("/internal")
@Operation(hidden = true)
public String internalEndpoint() {
    return "Internal information";
}
```

### **Hide an entire controller**

```
import io.swagger.v3.oas.annotations.Hidden;

@Hidden
@RestController
@RequestMapping("/api/internal")
public class InternalController {

}
```

### **Hide a method parameter**

```
@GetMapping
public List<ProductResponse> getProducts(
    @Parameter(hidden = true)
    HttpServletRequest request
) {
    return productService.findAll();
}
```

### **Hide a DTO field**

```
@Schema(hidden = true)
private String internalReference;
```

Hiding an endpoint or field from OpenAPI does not prevent users from accessing it or receiving it in an actual response.

## **19. Mark an endpoint as deprecated**

You can indicate that an endpoint is deprecated and should no longer be used.

```
@Deprecated
@GetMapping("/old")
@Operation(
    summary = "Get products using the old API",
    description = "Deprecated. Use GET /api/products instead.",
    deprecated = true
)
public List<ProductResponse> getOldProducts() {
    return productService.findAll();
}
```

Swagger UI will visually mark the endpoint as deprecated.

## **20. Configure Springdoc using application.properties**

```
# Enable OpenAPI documentation
springdoc.api-docs.enabled=true

# OpenAPI JSON endpoint
springdoc.api-docs.path=/v3/api-docs

# Enable Swagger UI
springdoc.swagger-ui.enabled=true

# Swagger UI endpoint
springdoc.swagger-ui.path=/swagger-ui.html

# Document only REST API endpoints
springdoc.paths-to-match=/api/**

# Packages containing REST controllers
springdoc.packages-to-scan=com.example.demo.controller

# Sort operations by HTTP method
springdoc.swagger-ui.operations-sorter=method

# Sort tags alphabetically
springdoc.swagger-ui.tags-sorter=alpha

# Collapse operations by default
springdoc.swagger-ui.doc-expansion=none

# Enable endpoint filtering
springdoc.swagger-ui.filter=true

# Display request duration
springdoc.swagger-ui.display-request-duration=true

# Do not persist authorization tokens
springdoc.swagger-ui.persist-authorization=false
```

### **Equivalent application.yml**

```
springdoc:
  api-docs:
    enabled: true
    path: /v3/api-docs

  swagger-ui:
    enabled: true
    path: /swagger-ui.html
    operations-sorter: method
    tags-sorter: alpha
    doc-expansion: none
    filter: true
    display-request-duration: true
    persist-authorization: false

  paths-to-match: /api/**
  packages-to-scan: com.example.demo.controller
```

## **21. Disable Swagger UI in production**

If your API documentation should only be available in development, you can disable it using Spring profiles.

### **application-dev.properties**

```
springdoc.api-docs.enabled=true
springdoc.swagger-ui.enabled=true
```

### **application-prod.properties**

```
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

Start the application using the production profile:

```
java -jar application.jar --spring.profiles.active=prod
```

For APIs intended for external developers, you may instead want to keep documentation enabled while restricting access to authorized users.

## **22. Export OpenAPI documentation**

You can export the generated specification without using Swagger UI.

### **Export as JSON**

```
curl http://localhost:8080/v3/api-docs -o openapi.json
```

### **Export as YAML**

```
curl http://localhost:8080/v3/api-docs.yaml -o openapi.yaml
```

An exported OpenAPI YAML specification might look like this:

```
openapi: 3.1.0

info:
  title: Product Management API
  version: 1.0.0

paths:
  /api/products/{id}:
    get:
      tags:
        - Products
      summary: Get product by ID
      operationId: getProductById

      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
            format: int64

      responses:
        "200":
          description: Product found
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductResponse"

        "404":
          description: Product not found

components:
  schemas:
    ProductResponse:
      type: object
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
          example: Laptop
        description:
          type: string
        price:
          type: number
          example: 999.99
```

The exported specification can be imported into Postman, Swagger Editor or OpenAPI Generator.

## **23. Generate Angular or Vue.js API clients**

One of the biggest advantages of OpenAPI is that you can automatically generate frontend API clients instead of manually writing HTTP services and TypeScript interfaces.

### **Install OpenAPI Generator**

```
npm install -g @openapitools/openapi-generator-cli
```

### **Generate an Angular client**

```
openapi-generator-cli generate \
    -i http://localhost:8080/v3/api-docs \
    -g typescript-angular \
    -o ./generated/angular-api
```

### **Generate a Vue.js client using Axios**

```
openapi-generator-cli generate \
    -i http://localhost:8080/v3/api-docs \
    -g typescript-axios \
    -o ./generated/vue-api
```

The generated clients can include TypeScript models, API methods, request and response types, authentication configuration and HTTP request handling.

This is particularly useful when your Spring Boot backend is consumed by Angular or Vue.js applications.

## **24. Reduce annotation duplication using custom annotations**

For larger REST APIs, adding the same response documentation to every method can become repetitive.

You can create reusable annotations.

### **StandardErrorResponses.java**

```
package com.example.demo.documentation;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

import com.example.demo.dto.ErrorResponse;

import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;

@Target({
    ElementType.METHOD,
    ElementType.TYPE
})
@Retention(RetentionPolicy.RUNTIME)
@ApiResponses({
    @ApiResponse(
        responseCode = "400",
        description = "Invalid request",
        content = @Content(
            schema = @Schema(
                implementation = ErrorResponse.class
            )
        )
    ),
    @ApiResponse(
        responseCode = "404",
        description = "Resource not found",
        content = @Content(
            schema = @Schema(
                implementation = ErrorResponse.class
            )
        )
    )
})
public @interface StandardErrorResponses {
}
```

Then use the custom annotation:

```
@PutMapping("/{id}")
@StandardErrorResponses
@Operation(summary = "Update a product")
@ApiResponse(
    responseCode = "200",
    description = "Product updated successfully"
)
public ProductResponse updateProduct(
    @PathVariable("id") Long id,
    @Valid @RequestBody ProductRequest request
) {
    return productService.update(id, request);
}
```

Only apply reusable response annotations to operations for which those responses are valid.

## **25. Summary of the most important OpenAPI annotations**

| Annotation             | Applied to                  | Purpose                                   |
| ---------------------- | --------------------------- | ----------------------------------------- |
| `@OpenAPIDefinition`   | Configuration class         | Global API configuration                  |
| `@Info`                | OpenAPI definition          | API metadata                              |
| `@Server`              | OpenAPI definition          | Server configuration                      |
| `@Contact`             | API information             | Contact details                           |
| `@License`             | API information             | License information                       |
| `@Tag`                 | Controller                  | Groups endpoints                          |
| `@Operation`           | Method                      | Describes an endpoint                     |
| `@Parameter`           | Method parameter            | Documents request parameters              |
| `@RequestBody`         | Method or parameter         | Documents request bodies                  |
| `@Schema`              | DTO or field                | Documents data models                     |
| `@ArraySchema`         | Content or schema           | Documents arrays                          |
| `@ApiResponse`         | Method or controller        | Documents an HTTP response                |
| `@ApiResponses`        | Method or controller        | Documents multiple responses              |
| `@Content`             | Request or response         | Defines content structure                 |
| `@ExampleObject`       | Request or response content | Provides examples                         |
| `@Header`              | Response                    | Documents HTTP response headers           |
| `@SecurityScheme`      | Configuration class         | Defines authentication                    |
| `@SecurityRequirement` | Controller or method        | Declares authentication requirements      |
| `@ParameterObject`     | Method parameter            | Expands object properties into parameters |
| `@Hidden`              | Class or method             | Excludes elements from documentation      |

## **26. Recommended best practices**

For a professional Spring Boot REST API, I recommend the following:

- **Use DTOs instead of JPA entities.** Avoid exposing database structures and internal fields.
- **Document every endpoint using&#x20;**`@Operation`**.** Include meaningful summaries and descriptions.
- **Document actual HTTP responses.** Include successful and expected error responses.
- **Use&#x20;**`@Schema`**&#x20;for DTO fields.** Provide realistic example values.
- **Use Jakarta Validation.** Allow Springdoc to infer validation constraints automatically.
- **Use consistent error responses.** Implement centralized exception handling with `@RestControllerAdvice`.
- **Document JWT authentication.** Allow authorized developers to test protected endpoints.
- **Use unique operation IDs.** This improves automatically generated frontend clients.
- **Avoid unnecessary annotations.** Springdoc can infer many types and parameters directly from Java code.
- **Validate your OpenAPI specification in CI/CD.** Ensure documentation remains synchronized with the implementation.
- **Restrict production documentation access** when the API is intended for internal use.

For most Spring Boot applications, the combination of `@Tag`, `@Operation`, `@Parameter`, `@Schema`, `@ApiResponse` and `@SecurityRequirement` is sufficient to produce comprehensive, professional API documentation.

The examples above assume an existing product service and a Spring MVC application. They are illustrative code snippets rather than a complete, compiled application.

### **Official documentation**

| Resource                          | Link                                                                                                              |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Springdoc OpenAPI — Spring Boot 4 | [springdoc.org](https://springdoc.org/?utm_source=chatgpt.com)                                                    |
| Springdoc OpenAPI — Spring Boot 3 | [springdoc.org/v2](https://springdoc.org/v2/?utm_source=chatgpt.com)                                              |
| OpenAPI specification             | [spec.openapis.org](https://spec.openapis.org/oas/latest.html?utm_source=chatgpt.com)                             |
| Swagger annotations               | [Swagger Core](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations?utm_source=chatgpt.com) |
| OpenAPI Generator                 | [openapi-generator.tech](https://openapi-generator.tech/?utm_source=chatgpt.com)                                  |
| Swagger Editor                    | [editor.swagger.io](https://editor.swagger.io/?utm_source=chatgpt.com)                                            |
