# 🛠️ Config Server

O **Config Server** centraliza as configurações de todos os microserviços do projeto **MyMicroservice**.

Todos os microserviços podem buscar suas configurações aqui, permitindo mudanças centralizadas sem necessidade de recompilar cada serviço.

---

## ⚙️ Funções
- Servir arquivos de configuração para outros microserviços (`service-main`, `service-notification`, `service-tasks`)  
- Centralizar todas as propriedades dos serviços (`.properties` ou `.yml`)  
- Facilitar manutenção e padronização das configurações

---

## 📌 Propriedades importantes

```properties
spring.application.name=service-main
server.port=8888
spring.cloud.config.server.git.uri=https://github.com/oscarchinene/config-server.git
spring.cloud.config.server.git.clone-on-start=true
spring.cloud.config.server.git.search-paths=config
eureka.client.register-with-eureka=false
```
- Prefixo das URLs de configuração: /config

## 🚀 Executando localmente
```
mvn spring-boot:run
````

## Configurações disponíveis em:
- http://localhost:8888/config

## 🔗 Dependências

Microserviços que consomem as configs:

- service-main

- service-notification

- service-tasks
