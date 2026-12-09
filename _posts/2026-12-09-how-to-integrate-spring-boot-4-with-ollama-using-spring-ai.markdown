---
layout: post
title:  "How to integrate Spring Boot 4 with Ollama using Spring AI"
date:   2026-12-09 06:46:56
categories: Java
description: How to integrate Spring Boot 4 with Ollama using Spring AI
keywords: [Andrei Pall, blog, mvc, maven, java, spring, framework]
excerpt: Spring AI provides native integration with Ollama, allowing you to run large language models (LLMs) locally and integrate them into Spring Boot applications without requiring an external AI provider or an API key.
---
Spring AI provides native integration with **Ollama**, allowing you to run large language models (LLMs) locally and integrate them into Spring Boot applications without requiring an external AI provider or an API key.

In this tutorial, we will create a Spring Boot 4 REST API that communicates with Ollama using Spring AI, covering:

- Installing and configuring Ollama.
- Configuring Spring Boot 4 and Spring AI.
- Using `ChatClient` and `ChatModel`.
- Creating REST API endpoints.
- Using system prompts.
- Streaming AI responses.
- Maintaining conversation history.
- Returning structured Java objects.
- Generating text embeddings.

## **1. Application architecture**

Spring AI acts as an abstraction layer between your Java application and the AI model. You can later replace Ollama with another supported AI provider without rewriting most of your application logic.

## **2. Install Ollama**

On Linux, install Ollama using:

```
curl -fsSL https://ollama.com/install.sh | sh
```

For Windows and macOS, download the installer from [ollama.com/download](https://ollama.com/download?utm_source=chatgpt.com).

Download a language model:

```
ollama pull llama3.2
```

Alternatively, you can use other models:

```
ollama pull qwen3:8b
ollama pull gemma3:4b
ollama pull mistral
```

List the installed models:

```
ollama list
```

Test the model directly from the terminal:

```
ollama run llama3.2
```

Start the Ollama server if it is not already running:

```
ollama serve
```

By default, Ollama exposes its REST API at:

```
http://localhost:11434
```

You can verify that the server is running using:

```
curl http://localhost:11434/api/tags
```

You can also run Ollama using Docker:

```
docker run -d \
  --name ollama \
  -p 127.0.0.1:11434:11434 \
  -v ollama:/root/.ollama \
  ollama/ollama
```

Download the model inside the container:

```
docker exec -it ollama ollama pull llama3.2
```

## **3. Create a Spring Boot 4 project**

Go to [Spring Initializr](https://start.spring.io/?utm_source=chatgpt.com) and create a project with the following configuration:

| Property    | Value       |
| ----------- | ----------- |
| Project     | Maven       |
| Language    | Java        |
| Spring Boot | 4.x         |
| Group       | com.example |
| Artifact    | ollama-demo |
| Packaging   | Jar         |
| Java        | 21          |
| Spring AI   | 2.0.x       |

Add the following dependencies:

- Spring Web
- Ollama
- Validation

### **Maven configuration (pom.xml)**

For Spring Boot 4, use the Spring AI 2.x generation rather than Spring AI 1.x.

The following example targets the Spring AI 2.0 API.

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.0</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>ollama-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>21</java.version>
        <spring-ai.version>2.0.0</spring-ai.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-starter-model-ollama</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.ai</groupId>
                <artifactId>spring-ai-bom</artifactId>
                <version>${spring-ai.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

The `spring-ai-starter-model-ollama` dependency provides the necessary auto-configuration for connecting to Ollama.

The Spring AI BOM (Bill of Materials) manages the versions of Spring AI dependencies.

**Version note:** The versions above illustrate the 4.0/2.0 generation. Use the compatible release and patch versions offered by Spring Initializr. I have not compiled this project against that exact dependency combination.

## **4. Configure the Ollama connection**

Open `src/main/resources/application.properties`:

```
spring.application.name=ollama-demo

server.port=8080

spring.ai.model.chat=ollama
spring.ai.model.embedding=none

spring.ai.ollama.base-url=http://localhost:11434

spring.ai.ollama.chat.model=llama3.2
spring.ai.ollama.chat.temperature=0.3
spring.ai.ollama.chat.num-ctx=8192
spring.ai.ollama.chat.num-predict=2048
spring.ai.ollama.chat.keep-alive=10m

spring.ai.ollama.init.pull-model-strategy=never
```

### **Configuration properties explained**

| Property              | Description                                            |
| --------------------- | ------------------------------------------------------ |
| `base-url`            | URL of the Ollama server                               |
| `model`               | Language model used to generate responses              |
| `temperature`         | Controls randomness and creativity                     |
| `num-ctx`             | Size of the context window                             |
| `num-predict`         | Maximum number of generated tokens                     |
| `keep-alive`          | How long the model remains loaded in memory            |
| `pull-model-strategy` | Determines whether models are automatically downloaded |

Spring AI's newer Ollama configuration uses properties directly under `spring.ai.ollama.chat`, rather than the older `spring.ai.ollama.chat.options` prefix.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



### **Understanding temperature**

More predictable

More creative

**0.0–0.5**

Extraction, classification, coding

**0.5–1.0**

General conversations

**1.0–2.0**

Creative writing, brainstorming

Lower temperatures generally produce more consistent responses, but do not guarantee factual accuracy.

## **5. Project directory structure**

We will organize the application using controllers, services, configuration classes and DTOs.

```
src/main/java/com/example/ollamademo/
│
├── OllamaDemoApplication.java
│
├── config/
│   └── AiConfig.java
│
├── controller/
│   ├── ChatController.java
│   ├── ConversationController.java
│   ├── StructuredOutputController.java
│   └── EmbeddingController.java
│
├── service/
│   ├── ChatService.java
│   ├── ConversationService.java
│   ├── StructuredOutputService.java
│   └── EmbeddingService.java
│
└── dto/
    ├── ChatRequest.java
    ├── ChatResult.java
    └── CountryInfo.java

src/main/resources/
└── application.properties
```

## **6. Create the main application class**

**OllamaDemoApplication.java**

```
package com.example.ollamademo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OllamaDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(OllamaDemoApplication.class, args);
    }
}
```

## **7. Generate AI responses using ChatClient**

`ChatClient` is a high-level, fluent API for interacting with language models.

It supports synchronous responses, streaming, prompt templates, conversation memory, structured output and tool calling.

### **Configure ChatClient**

**config/AiConfig.java**

```
package com.example.ollamademo.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AiConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder.build();
    }
}
```

Spring AI automatically configures the `ChatClient.Builder` using the configured Ollama chat model.

### **Create the request DTO**

**dto/ChatRequest.java**

```
package com.example.ollamademo.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record ChatRequest(

    @NotBlank
    @Size(max = 10000)
    String message

) {}
```

### **Create the response DTO**

**dto/ChatResult.java**

```
package com.example.ollamademo.dto;

public record ChatResult(String response) {}
```

### **Create the service**

**service/ChatService.java**

```
package com.example.ollamademo.service;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class ChatService {

    private final ChatClient chatClient;

    public ChatService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String chat(String message) {

        return chatClient.prompt()
                .user(message)
                .call()
                .content();
    }
}
```

### **Explanation**

| Method      | Description                    |
| ----------- | ------------------------------ |
| `prompt()`  | Creates a new prompt           |
| `user()`    | Sets the user's message        |
| `call()`    | Executes a synchronous request |
| `content()` | Extracts the generated text    |

### **Create the REST controller**

**controller/ChatController.java**

```
package com.example.ollamademo.controller;

import com.example.ollamademo.dto.ChatRequest;
import com.example.ollamademo.dto.ChatResult;
import com.example.ollamademo.service.ChatService;

import jakarta.validation.Valid;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/ai")
public class ChatController {

    private final ChatService chatService;

    public ChatController(ChatService chatService) {
        this.chatService = chatService;
    }

    @PostMapping("/chat")
    public ChatResult chat(
            @Valid @RequestBody ChatRequest request) {

        String response = chatService.chat(request.message());

        return new ChatResult(response);
    }
}
```

### **Test the REST API**

Start the Spring Boot application:

```
mvn spring-boot:run
```

Send a POST request:

```
curl -X POST http://localhost:8080/api/ai/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"What is dependency injection in Java?"}'
```

Example response:

```
{
    "response": "Dependency injection is a design pattern in which an object's dependencies are provided externally instead of being created by the object itself."
}
```

## **8. Generate responses using ChatModel**

Spring AI also provides the lower-level `ChatModel` interface.

Unlike `ChatClient`, it provides more direct access to the prompt, generated responses and model metadata.

```
package com.example.ollamademo.service;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.stereotype.Service;

@Service
public class ChatModelService {

    private final ChatModel chatModel;

    public ChatModelService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public String chat(String message) {

        ChatResponse response = chatModel.call(
                new Prompt(message)
        );

        return response.getResult()
                .getOutput()
                .getText();
    }
}
```

A shorter version is:

```
public String chat(String message) {
    return chatModel.call(message);
}
```

### **ChatClient vs ChatModel**

| Feature             | ChatClient                   | ChatModel          |
| ------------------- | ---------------------------- | ------------------ |
| Abstraction level   | High                         | Low                |
| Fluent API          | Yes                          | No                 |
| Streaming           | Yes                          | Yes                |
| Advisors            | Yes                          | Manual integration |
| Conversation memory | Advisor-based                | Manual management  |
| Structured output   | Built-in convenience methods | Manual conversion  |
| Model metadata      | Yes                          | Yes                |
| Ease of use         | High                         | Medium             |

**Recommendation:** Use `ChatClient` for most Spring Boot applications. Use `ChatModel` when you need more direct control over model interactions.

## **9. Working with system prompts**

A system prompt defines the role, behavior and instructions of the AI model.

There are three common message roles:

| Role      | Description                               |
| --------- | ----------------------------------------- |
| System    | Instructions defining model behavior      |
| User      | Question or request submitted by the user |
| Assistant | Previous response generated by the model  |

**System message**

You are a Java developer. Explain concepts using short code examples.

**User message**

What is a Java record?

**Assistant response**\
A record is a compact Java type for representing data.

`public record User(String name, int age) {}`

### **Set a system prompt for an individual request**

Add the following method to `ChatService`:

```
public String askJavaExpert(String message) {

    return chatClient.prompt()
            .system("""
                You are an experienced Java and Spring Boot developer.
                Provide clear explanations and practical code examples.
                If you do not know the answer, say so.
                """)
            .user(message)
            .call()
            .content();
}
```

Add a new endpoint to `ChatController`:

```
@PostMapping("/java")
public ChatResult askJavaExpert(
        @Valid @RequestBody ChatRequest request) {

    return new ChatResult(
            chatService.askJavaExpert(request.message())
    );
}
```

### **Configure a default system prompt**

You can also configure a system prompt that applies to all requests using a particular `ChatClient`.

Modify `AiConfig.java`:

```
@Bean
public ChatClient chatClient(ChatClient.Builder builder) {

    return builder
            .defaultSystem("""
                You are a helpful programming assistant.
                Provide accurate and concise answers.
                Include code examples when appropriate.
                """)
            .build();
}
```

System prompts are behavioral instructions, not a security boundary. A user may still attempt to override them through prompt injection.

## **10. Working with prompt templates**

Prompt templates allow you to create reusable prompts containing dynamic parameters.

For example, you can create a method that translates text into a specified language.

Add this method to `ChatService`:

```
public String translate(String text, String language) {

    return chatClient.prompt()
            .system("You are a professional translator.")
            .user(u -> u
                    .text("""
                        Translate the following text into {language}.

                        Text: {text}

                        Return only the translated text.
                        """)
                    .param("language", language)
                    .param("text", text))
            .call()
            .content();
}
```

Add the following endpoint:

```
@PostMapping("/translate")
public ChatResult translate(
        @RequestParam String language,
        @Valid @RequestBody ChatRequest request) {

    return new ChatResult(
            chatService.translate(
                    request.message(),
                    language
            )
    );
}
```

Example request:

```
curl -X POST \
  "http://localhost:8080/api/ai/translate?language=Dutch" \
  -H "Content-Type: application/json" \
  -d '{"message":"The website has been successfully archived."}'
```

Example response:

```
{
    "response": "De website is succesvol gearchiveerd."
}
```

## **11. Configure the AI model dynamically**

You can override the default model configuration for individual requests using `OllamaChatOptions`.

```
import org.springframework.ai.ollama.api.OllamaChatOptions;
```

Add the following method to `ChatService`:

```
public String chatWithOptions(String message) {

    return chatClient.prompt()
            .user(message)
            .options(
                OllamaChatOptions.builder()
                        .model("qwen3:8b")
                        .temperature(0.2)
                        .numPredict(1024)
                        .build()
            )
            .call()
            .content();
}
```

This request uses `qwen3:8b` instead of the default `llama3.2` model.

Make sure that the model is installed:

```
ollama pull qwen3:8b
```

You can also define separate methods for different types of tasks.

```
public String generateCreativeText(String message) {

    return chatClient.prompt()
            .user(message)
            .options(
                OllamaChatOptions.builder()
                        .temperature(1.2)
                        .build()
            )
            .call()
            .content();
}
```

```
public String classifyText(String message) {

    return chatClient.prompt()
            .user(message)
            .options(
                OllamaChatOptions.builder()
                        .temperature(0.0)
                        .build()
            )
            .call()
            .content();
}
```

`OllamaChatOptions` is the newer model-specific configuration class replacing the older `OllamaOptions` API.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home



## **12. Streaming AI responses**

By default, synchronous requests wait until the entire response has been generated.

Streaming allows the application to receive and display the response progressively, similar to ChatGPT.

### **Synchronous vs streaming responses**

Illustrative response generation timelineStreaming reduces the time before the user sees the first part of the answer, not necessarily the total generation time.

### **Add a streaming service method**

```
import reactor.core.publisher.Flux;
```

```
public Flux<String> stream(String message) {

    return chatClient.prompt()
            .user(message)
            .stream()
            .content();
}
```

`Flux<String>` represents an asynchronous sequence of text fragments.

### **Create a streaming endpoint**

Add the following imports to `ChatController`:

```
import org.springframework.http.MediaType;
import reactor.core.publisher.Flux;
```

Add the endpoint:

```
@PostMapping(
    value = "/stream",
    produces = MediaType.TEXT_EVENT_STREAM_VALUE
)
public Flux<String> stream(
        @Valid @RequestBody ChatRequest request) {

    return chatService.stream(request.message());
}
```

Spring MVC supports adapting reactive return types for streaming responses, so you do not need to convert your entire application to WebFlux.

### **Test the streaming endpoint**

```
curl -N -X POST http://localhost:8080/api/ai/stream \
  -H "Content-Type: application/json" \
  -d '{"message":"Explain Spring Boot in detail."}'
```

The response will contain Server-Sent Events similar to:

```
data:Spring

data: Boot

data: is

data: a framework

data: that simplifies Java application development.
```

### **Display streaming responses using JavaScript**

```
<textarea id="message"></textarea>

<button id="send">Send</button>

<pre id="response"></pre>

<script>
document.getElementById("send").addEventListener(
    "click",
    async function () {

        const output = document.getElementById("response");
        const message = document.getElementById("message").value;

        output.textContent = "";

        const response = await fetch("/api/ai/stream", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({ message })
        });

        if (!response.ok || !response.body) {
            output.textContent = "Unable to generate response.";
            return;
        }

        const reader = response.body
            .pipeThrough(new TextDecoderStream())
            .getReader();

        let buffer = "";

        while (true) {

            const { done, value } = await reader.read();

            if (done) {
                break;
            }

            buffer += value;

            let match;

            while ((match = /\r?\n\r?\n/.exec(buffer)) !== null) {

                const event = buffer.slice(0, match.index);

                buffer = buffer.slice(
                    match.index + match[0].length
                );

                const data = event
                    .split(/\r?\n/)
                    .filter(line => line.startsWith("data:"))
                    .map(line => line.slice(5).replace(/^ /, ""))
                    .join("\n");

                output.textContent += data;
            }
        }
    }
);
</script>
```

Using `textContent` instead of `innerHTML` prevents generated HTML or JavaScript from being executed in the browser.

## **13. Maintaining conversation history**

Language models do not automatically remember previous requests made through your REST API.

For example, without conversation memory:

```
User: My name is Andrei.

AI: Nice to meet you, Andrei!

User: What is my name?

AI: I don't know your name.
```

Spring AI 2.0 provides the `ChatMemory` abstraction and the `MessageChatMemoryAdvisor` to manage conversation context.

### **Create a conversation service**

**service/ConversationService.java**

```
package com.example.ollamademo.service;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.stereotype.Service;

@Service
public class ConversationService {

    private final ChatClient chatClient;
    private final ChatMemory chatMemory;

    public ConversationService(
            ChatClient.Builder builder,
            ChatMemory chatMemory) {

        this.chatMemory = chatMemory;

        this.chatClient = builder
                .defaultAdvisors(
                    MessageChatMemoryAdvisor
                            .builder(chatMemory)
                            .build()
                )
                .build();
    }

    public String chat(
            String conversationId,
            String message) {

        return chatClient.prompt()
                .user(message)
                .advisors(advisor -> advisor.param(
                        ChatMemory.CONVERSATION_ID,
                        conversationId
                ))
                .call()
                .content();
    }

    public void clearConversation(String conversationId) {

        chatMemory.clear(conversationId);
    }
}
```

By default, Spring AI uses an in-memory repository and a message-window implementation that retains up to 20 messages. You must explicitly provide the conversation ID when using memory advisors.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home



### **Create a conversation controller**

**controller/ConversationController.java**

```
package com.example.ollamademo.controller;

import com.example.ollamademo.dto.ChatRequest;
import com.example.ollamademo.dto.ChatResult;
import com.example.ollamademo.service.ConversationService;

import jakarta.validation.Valid;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/ai/conversations")
public class ConversationController {

    private final ConversationService conversationService;

    public ConversationController(
            ConversationService conversationService) {

        this.conversationService = conversationService;
    }

    @PostMapping("/{conversationId}")
    public ChatResult chat(
            @PathVariable String conversationId,
            @Valid @RequestBody ChatRequest request) {

        return new ChatResult(
                conversationService.chat(
                        conversationId,
                        request.message()
                )
        );
    }

    @DeleteMapping("/{conversationId}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void clearConversation(
            @PathVariable String conversationId) {

        conversationService.clearConversation(conversationId);
    }
}
```

### **Test conversation memory**

First request:

```
curl -X POST \
  http://localhost:8080/api/ai/conversations/demo-123 \
  -H "Content-Type: application/json" \
  -d '{"message":"My name is Andrei."}'
```

Second request using the same conversation ID:

```
curl -X POST \
  http://localhost:8080/api/ai/conversations/demo-123 \
  -H "Content-Type: application/json" \
  -d '{"message":"What is my name?"}'
```

Example response:

```
{
    "response": "Your name is Andrei."
}
```

Delete the conversation:

```
curl -X DELETE \
  http://localhost:8080/api/ai/conversations/demo-123
```

### **Configure the memory window**

To retain up to 50 messages instead of the default window, add a bean to `AiConfig`:

```
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.MessageWindowChatMemory;
```

```
@Bean
public ChatMemory chatMemory() {

    return MessageWindowChatMemory.builder()
            .maxMessages(50)
            .build();
}
```

The default in-memory implementation loses its data when the application restarts. For persistent conversation memory, consider a JDBC-backed repository.

**Security:** In production, protect conversation endpoints with Spring Security and verify that the authenticated user owns the requested conversation ID. Otherwise, users could access or delete other users' conversation memory.

## **14. Returning structured output using Java objects**

Instead of returning unstructured text, Spring AI can convert an AI-generated response into a Java object.

This is particularly useful when integrating AI functionality into REST APIs consumed by Angular or Vue applications.

### **Create a DTO**

**dto/CountryInfo.java**

```
package com.example.ollamademo.dto;

import java.util.List;

public record CountryInfo(
        String name,
        String capital,
        String currency,
        List<String> officialLanguages,
        List<String> touristAttractions
) {}
```

### **Create a structured output service**

**service/StructuredOutputService.java**

```
package com.example.ollamademo.service;

import com.example.ollamademo.dto.CountryInfo;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class StructuredOutputService {

    private final ChatClient chatClient;

    public StructuredOutputService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public CountryInfo getCountryInfo(String country) {

        return chatClient.prompt()
                .user(u -> u
                        .text("""
                            Provide information about {country}.

                            Include its name, capital, currency,
                            official languages and five tourist attractions.
                            """)
                        .param("country", country))
                .call()
                .entity(CountryInfo.class);
    }
}
```

The `entity()` method instructs the model to produce structured data and converts the resulting content into the specified Java type.

### **Create a controller**

**controller/StructuredOutputController.java**

```
package com.example.ollamademo.controller;

import com.example.ollamademo.dto.CountryInfo;
import com.example.ollamademo.service.StructuredOutputService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/ai")
public class StructuredOutputController {

    private final StructuredOutputService service;

    public StructuredOutputController(
            StructuredOutputService service) {

        this.service = service;
    }

    @GetMapping("/country")
    public CountryInfo getCountryInfo(
            @RequestParam String name) {

        return service.getCountryInfo(name);
    }
}
```

Test the endpoint:

```
curl "http://localhost:8080/api/ai/country?name=Romania"
```

Example response:

```
{
    "name": "Romania",
    "capital": "Bucharest",
    "currency": "Romanian Leu",
    "officialLanguages": [
        "Romanian"
    ],
    "touristAttractions": [
        "Bran Castle",
        "Peles Castle",
        "Palace of Parliament",
        "Danube Delta",
        "Transfagarasan Highway"
    ]
}
```

### **Returning a list of Java objects**

You can also return collections using `ParameterizedTypeReference`.

```
import java.util.List;
import org.springframework.core.ParameterizedTypeReference;
```

```
public List<CountryInfo> getCountries() {

    return chatClient.prompt()
            .user("""
                Provide information about Romania,
                Germany and France.
                """)
            .call()
            .entity(
                new ParameterizedTypeReference<
                    List<CountryInfo>>() {}
            );
}
```

Structured output is not guaranteed to be valid or factually correct. Handle conversion exceptions and validate the generated objects before storing them in a database or using them for business operations.

## **15. Generating text embeddings using Ollama**

An embedding is a numerical vector representing the semantic meaning of text.

Embeddings are commonly used for semantic search, document similarity, recommendations, document classification and Retrieval-Augmented Generation (RAG).

Conceptual visualization: semantically related text tends to have nearby vector representations. Real embeddings have many more dimensions.

### **Download an embedding model**

```
ollama pull nomic-embed-text
```

### **Configure the embedding model**

Replace `spring.ai.model.embedding=none` in `application.properties` with:

```
spring.ai.model.embedding=ollama

spring.ai.ollama.embedding.options.model=nomic-embed-text
```

The existing Ollama starter also provides embedding model integration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home



### **Create an embedding service**

**service/EmbeddingService.java**

```
package com.example.ollamademo.service;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.stereotype.Service;

@Service
public class EmbeddingService {

    private final EmbeddingModel embeddingModel;

    public EmbeddingService(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    public float[] embed(String text) {

        return embeddingModel.embed(text);
    }
}
```

### **Create an embedding controller**

**controller/EmbeddingController.java**

```
package com.example.ollamademo.controller;

import com.example.ollamademo.dto.ChatRequest;
import com.example.ollamademo.service.EmbeddingService;

import jakarta.validation.Valid;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/ai")
public class EmbeddingController {

    private final EmbeddingService embeddingService;

    public EmbeddingController(
            EmbeddingService embeddingService) {

        this.embeddingService = embeddingService;
    }

    @PostMapping("/embedding")
    public float[] embed(
            @Valid @RequestBody ChatRequest request) {

        return embeddingService.embed(request.message());
    }
}
```

Test the endpoint:

```
curl -X POST http://localhost:8080/api/ai/embedding \
  -H "Content-Type: application/json" \
  -d '{"message":"Spring Boot is a Java framework."}'
```

Example response (truncated):

```
[
    0.02341,
    -0.05632,
    0.01254,
    0.08732,
    -0.03421
]
```

### **Calculate cosine similarity between two texts**

Cosine similarity measures the similarity between two vectors.

\\[ \operatorname{similarity}(A,B)= \frac{A\cdot B}{\\|A\\|\\|B\\|} \\]

Add the following method to `EmbeddingService`:

```
public double similarity(String first, String second) {

    float[] a = embeddingModel.embed(first);
    float[] b = embeddingModel.embed(second);

    if (a.length != b.length) {
        throw new IllegalArgumentException(
                "Vector dimensions must match"
        );
    }

    double dotProduct = 0;
    double normA = 0;
    double normB = 0;

    for (int i = 0; i < a.length; i++) {

        dotProduct += (double) a[i] * b[i];
        normA += (double) a[i] * a[i];
        normB += (double) b[i] * b[i];
    }

    if (normA == 0 || normB == 0) {
        throw new IllegalArgumentException(
                "Zero-length vector"
        );
    }

    return dotProduct /
            (Math.sqrt(normA) * Math.sqrt(normB));
}
```

Example illustrative similarity scores:

Reference text: "Spring Boot is a Java framework."

Spring Boot simplifies Java development.

0.91

Symfony is a PHP framework.

0.63

The weather is sunny today.

0.12

These values are hypothetical, not measured model results.

For example, you could store embeddings in an Apache Solr `DenseVectorField` and combine traditional keyword search with semantic search in a web archive application.

## **16. Tool calling**

Tool calling allows an AI model to invoke Java methods to retrieve information or perform operations.

Instead of relying exclusively on its training data, the model can request information from your database, REST API or application services.

### **Create a tool**

**tool/ProductTools.java**

```
package com.example.ollamademo.tool;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

@Component
public class ProductTools {

    @Tool(description = "Get the current price of a product")
    public String getProductPrice(
            @ToolParam(description = "The product name")
            String productName) {

        return switch (productName.toLowerCase()) {
            case "laptop" -> "999 EUR";
            case "monitor" -> "249 EUR";
            case "keyboard" -> "79 EUR";
            default -> "Product not found";
        };
    }
}
```

In a real application, this method could retrieve the price from a MySQL database using Spring Data JPA.

### **Register the tool with ChatClient**

```
package com.example.ollamademo.service;

import com.example.ollamademo.tool.ProductTools;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class ProductAiService {

    private final ChatClient chatClient;
    private final ProductTools productTools;

    public ProductAiService(
            ChatClient chatClient,
            ProductTools productTools) {

        this.chatClient = chatClient;
        this.productTools = productTools;
    }

    public String chat(String message) {

        return chatClient.prompt()
                .user(message)
                .tools(productTools)
                .call()
                .content();
    }
}
```

Example user request:

```
How much does a laptop cost?
```

The model can request execution of:

```
getProductPrice("laptop");
```

Example generated response:

```
The current price of the laptop is 999 EUR.
```

Tool calling requires a model that supports tools. For this example, a suitable model to try is `qwen3:8b`.

Always enforce authorization and validate tool arguments on the server. Never allow the model to execute arbitrary SQL queries or shell commands.

## **17. Automatically download Ollama models**

Spring AI can automatically download models when the application starts.

```
spring.ai.ollama.init.pull-model-strategy=when_missing
spring.ai.ollama.init.timeout=10m
spring.ai.ollama.init.max-retries=2
```

Available strategies:

| Strategy       | Description                                |
| -------------- | ------------------------------------------ |
| `never`        | Never automatically download models        |
| `when_missing` | Download models if they are missing        |
| `always`       | Request a model pull during initialization |

For production environments, it is preferable to download the required models before starting the application, avoiding unpredictable startup delays.

## **18. Which Ollama model should you use?**

The appropriate model depends on the available hardware and the type of task.

| Model              | Parameters | Approximate model download size | Use case                        |
| ------------------ | ---------- | ------------------------------- | ------------------------------- |
| `llama3.2:1b`      | 1B         | 1.3 GB                          | Lightweight tasks               |
| `llama3.2:3b`      | 3B         | 2 GB                            | Basic conversations             |
| `gemma3:4b`        | 4B         | 3.3 GB                          | General AI tasks                |
| `qwen3:8b`         | 8B         | 5.2 GB                          | Coding, reasoning, tool calling |
| `qwen3:14b`        | 14B        | 9.3 GB                          | More complex tasks              |
| `qwen3:32b`        | 32B        | 20 GB                           | Advanced reasoning              |
| `nomic-embed-text` | 137M       | 274 MB                          | Text embeddings                 |

Approximate sizes for common quantized Ollama distributions. Actual runtime RAM and VRAM requirements are higher and depend on context size and model configuration.

### **Approximate model storage requirements**

Llama 3.2 1B

1.3 GB

Llama 3.2 3B

2 GB

Gemma 3 4B

3.3 GB

Qwen3 8B

5.2 GB

Qwen3 14B

9.3 GB

Qwen3 32B

20 GB

For development on a typical computer, I would start with `llama3.2:3b` or `qwen3:8b`, depending on the available RAM and GPU.

You can find additional models in the [Ollama model library](https://ollama.com/library?utm_source=chatgpt.com).

## **19. Production security recommendations**

When integrating Ollama with a Spring Boot REST API, consider the following:

| Risk                           | Recommended solution                                 |
| ------------------------------ | ---------------------------------------------------- |
| Unauthorized API access        | Spring Security and JWT authentication               |
| Excessive AI requests          | Rate limiting and concurrency limits                 |
| Prompt injection               | Restrict model permissions and validate tool calls   |
| Excessive resource consumption | Limit input size, context size and output tokens     |
| Cross-site scripting           | Escape generated output before rendering             |
| Conversation data leaks        | Verify conversation ownership                        |
| Invalid AI-generated JSON      | Validate structured responses                        |
| Ollama exposed publicly        | Restrict network access using firewall rules         |
| AI hallucinations              | Verify generated information against trusted sources |
| Slow responses                 | Configure timeouts and use streaming                 |
| Sensitive information in logs  | Avoid logging complete prompts and responses         |

Ollama's local API does not provide application-level authentication by default. It should not be exposed directly to the public internet.

A recommended production architecture is:

## **20. REST API endpoints summary**

The following endpoints have been implemented throughout this tutorial.

| Method | Endpoint                     | Description                   |
| ------ | ---------------------------- | ----------------------------- |
| POST   | `/api/ai/chat`               | Generate an AI response       |
| POST   | `/api/ai/java`               | Chat with a Java expert       |
| POST   | `/api/ai/translate`          | Translate text                |
| POST   | `/api/ai/stream`             | Stream an AI response         |
| POST   | `/api/ai/conversations/{id}` | Chat with conversation memory |
| DELETE | `/api/ai/conversations/{id}` | Clear conversation memory     |
| GET    | `/api/ai/country`            | Return structured information |
| POST   | `/api/ai/embedding`          | Generate text embeddings      |

## **21. Spring AI vs Symfony AI**

If you are familiar with Symfony AI, the following table shows the approximate equivalent concepts in Spring AI.

| Feature                | Spring AI                | Symfony AI         |
| ---------------------- | ------------------------ | ------------------ |
| AI integration         | Spring AI starters       | AI Bundle          |
| High-level interaction | `ChatClient`             | Agent              |
| Low-level interaction  | `ChatModel`              | Platform           |
| System instructions    | System prompt            | System message     |
| Conversation memory    | `ChatMemory`             | Message store      |
| Model configuration    | `OllamaChatOptions`      | Model options      |
| Structured output      | `entity()`               | Structured output  |
| Tool calling           | `@Tool`                  | `#[AsTool]`        |
| Embeddings             | `EmbeddingModel`         | Embedding model    |
| Vector storage         | `VectorStore`            | Store              |
| Streaming              | `Flux<String>`           | Streamed results   |
| Configuration          | `application.properties` | YAML configuration |
| Dependency management  | Maven / Gradle           | Composer           |

Both frameworks allow you to integrate local AI models without directly implementing Ollama's HTTP API.

## **22. Official documentation**

- [Spring AI 2.0 documentation](https://docs.spring.io/spring-ai/reference/2.0/?utm_source=chatgpt.com)
- [Spring AI Ollama Chat](https://docs.spring.io/spring-ai/reference/2.0/api/chat/ollama-chat.html?utm_source=chatgpt.com)
- [Spring AI ChatClient API](https://docs.spring.io/spring-ai/reference/2.0/api/chatclient.html?utm_source=chatgpt.com)
- [Spring AI Chat Memory](https://docs.spring.io/spring-ai/reference/2.0/api/chat-memory.html?utm_source=chatgpt.com)
- [Spring AI Ollama Embeddings](https://docs.spring.io/spring-ai/reference/2.0/api/embeddings/ollama-embeddings.html?utm_source=chatgpt.com)
- [Ollama documentation](https://docs.ollama.com/?utm_source=chatgpt.com)
- [Spring Initializr](https://start.spring.io/?utm_source=chatgpt.com)

## **Conclusion**

Spring Boot 4 combined with Spring AI and Ollama provides a powerful solution for developing AI-enabled Java applications using locally hosted language models.

For most applications, I recommend the following stack:

| Component         | Recommendation                          |
| ----------------- | --------------------------------------- |
| Backend           | Spring Boot 4                           |
| Java              | Java 21 or later                        |
| AI framework      | Spring AI 2.x                           |
| AI server         | Ollama                                  |
| Chat API          | `ChatClient`                            |
| Language model    | Qwen3 8B                                |
| Embedding model   | Nomic Embed Text                        |
| Authentication    | Spring Security with JWT                |
| Persistent memory | JDBC-backed repository                  |
| Semantic search   | Apache Solr or a supported vector store |
| Frontend          | Angular or Vue.js                       |

This tutorial uses Maven, Java 21, Spring MVC and the Spring AI 2.0 memory API as implementation choices. The code examples have not been executed against a running Ollama instance, and generated responses are illustrative. Production authentication, exception handling and persistent memory configuration would need to be added before deploying the application publicly.
