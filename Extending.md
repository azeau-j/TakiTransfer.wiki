# Extending Guide
TakiTransfer is designed to be **extensible**, allowing developers to add new storage backends or features through plugins.
This guide will walk you through creating a custom storage provider.

TakiTransfer is a spring boot app, so plugins must be spring boot library

## Creating a Custom Storage Provider

### 1. Setup the project
Your plugin will need a few dependencies to compile:

#### Maven
```xml
<repositories>
    <repository>
        <id>github</id>
        <name>GitHub Packages</name>
        <url>https://maven.pkg.github.com/azeau-j/TakiTransfer</url>
    </repository>
</repositories>

<dependencies>
    <!-- TakiTransfer SDK -->
    <dependency>
        <groupId>com.azeauj</groupId>
        <artifactId>takitransfer-sdk</artifactId>
        <version>VERSION</version>
        <scope>provided</scope>
    </dependency>
    
    <!-- Spring Boot Starter -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
        <version>3.3.5</version>
    </dependency>
</dependencies>
```

#### Gradle
```groovy
repositories {
    maven {
        url 'https://maven.pkg.github.com/azeau-j/TakiTransfer'
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_USERNAME")
            password = project.findProperty("gpr.token") ?: System.getenv("GITHUB_TOKEN")
        }
    }

    mavenCentral()
}

dependencies {
    // TakiTransfer core
    compileOnly 'com.azeauj:takitransfer-sdk:VERSION'

    // Spring Boot Starter
    implementation 'org.springframework.boot:spring-boot-starter'
}
```

Since dependencies are host on github you will need to setup, your maven/gradle login to github. You can follow this [Guide](https://docs.github.com/fr/packages/working-with-a-github-packages-registry)

### 2. Create a Custom Storage Provider
All storage plugins must implement the StorageProvider interface:

```Java
package com.azeauj.takitransfer.storage;

import com.azeauj.takitransfer.config.TakiTransferProperties;

public interface StorageProvider {
    String getSystemName();
    void setProperties(TakiTransferProperties transferProperties);
    String storeData(byte[] data);
    byte[] getData(String key);
    void deleteData(String key);
}
```

#### Key Notes:
- getSystemName(): Must return a unique name, referenced in the configuration file.
- setProperties(TakiTransferProperties properties): Provides access to configuration and to the content of `conf.toml`. 
- storeData(byte[] data): Save uploaded file and return a unique key.
- getData(String key): Retrieve file bytes for download.
- deleteData(String key): Remove a stored file.

### 3. Auto-Configuration
To make your plugin automatically detected by TakiTransfer:

#### Step 1: Create Auto-Configuration Class
```Java
package com.example.mystorage;

import com.azeauj.takitransfer.storage.StorageProvider;
import com.azeauj.takitransfer.config.TakiTransferProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyStorageAutoConfiguration {

    @Bean
    public StorageProvider myStorageProvider(TakiTransferProperties properties) {
        MyStorageProvider provider = new MyStorageProvider();
        provider.setProperties(properties);
        return provider;
    }
}
```

#### Step 2: Register the Auto-Configuration

Create META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports:

```
com.example.mystorage.MyStorageAutoConfiguration
```

### 4. Packaging and Plugin Directory

1. Build your plugin JAR including compiled classes and the auto-configuration file.
2. Place the JAR in the plugin directory:
    ```
    /var/lib/takitransfer/plugins
    ```

### 5. Use Your Plugin

Update the TakiTransfer configuration file (/etc/takitransfer/conf.toml) with your provider’s system name:

```toml
storage_system = "my-custom-storage"

[storage_system_config]
# Your custom plugin properties go here
```

Restart TakiTransfer, and your custom storage system is ready.

### 6. Tips
- Ensure getSystemName() is unique to avoid conflicts with built-in providers.
- Keep plugins self-contained. Include any extra dependencies needed.
- Test your plugin thoroughly before deploying in production.