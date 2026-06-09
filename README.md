Sobre o Projeto

Este projeto demonstra a implementação de uma solução completa de autenticação e autorização utilizando Spring Security, incluindo:

Login com usuário e senha
Autenticação via JWT
Refresh Token
Autenticação em Dois Fatores (2FA)
Aplicativo Autenticador (Google Authenticator, Microsoft Authenticator, Authy)
Código enviado por E-mail
Login Social com Google
Login Social com GitHub
Controle de acesso baseado em Roles
Proteção de endpoints da API

  Tecnologias Utilizadas
  
Java 17
Spring Boot 3
Spring Security 6
Spring Data JPA
JWT (JSON Web Token)
OAuth2 Client
MySQL
Maven
Google Authenticator (TOTP)
Java Mail Sender

┌─────────────┐
│   Usuário   │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│ Login Inicial   │
│ Email + Senha   │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐
│ Spring Security │
└──────┬──────────┘
       │
       ▼
┌────────────────────┐
│ 2FA Ativado?       │
└──────┬───────┬─────┘
       │Não    │Sim
       ▼       ▼
 JWT      Envia Código
               │
               ▼
        Validação 2FA
               │
               ▼
        JWT + Refresh


Projeto desenvolvido por Matheus Faias como estudo avançado de autenticação e segurança utilizando Spring Security, OAuth2, JWT e autenticação em dois fatores (2FA).
