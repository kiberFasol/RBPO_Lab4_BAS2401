# Лабораторная работа 6 — Настройка HTTPS (TLS / PKI)

Приложение переведено на работу по протоколу **HTTPS** на порту **8443** с использованием 4-уровневой цепочки сертификатов X.509 (PKCS12):

```text
RBPO Root CA
└── RBPO Issuing CA
    └── Student-1БАС24003-IntermediateCA (alias: studentca)
        └── Student-1БАС24003-Server (alias: studentsrv)
```

- **Хранилище сервера:** `src/main/resources/student-1bas24003-srv.p12` (длина цепочки `studentsrv`: 4).
- **Артефакты CA и промежуточные файлы:** сохранены в папке `certs/`.
- **Конфигурация (`src/main/resources/application.properties`):**
  - `server.port=${SERVER_PORT:8443}`
  - `server.ssl.enabled=true`
  - `server.ssl.key-store=classpath:student-1bas24003-srv.p12`
  - `server.ssl.key-store-type=PKCS12`
  - `server.ssl.key-alias=studentsrv`

## Проверка HTTPS
1. Установите `certs/course-root-ca.crt` в «Доверенные корневые центры сертификации» ОС (SHA-256: `9A:D6:EC:24:B4:E6:18:A8:2C:4B:F7:E1:9C:8A:F3:F4:E0:22:68:03:A3:97:74:5C:98:79:F7:DC:06:11:36:DF`).
2. Запустите приложение: `mvn spring-boot:run`.
3. Откройте `https://localhost:8443` и проверьте цепочку сертификации в браузере.
