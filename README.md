# Santander - Ciberseguranca
Neste desafio utilizo um Kali Linux e faço um experimento de quebra de senhas com o Medusa.

# Auditoria de Segurança com Kali Linux, Medusa e Ambientes Vulneráveis

## 📌 Objetivos do Projeto
- Compreender ataques de força bruta no serviço FTP.
- Utilizar o Medusa para auditoria de autenticação.
- Publicar documentação técnica como portfólio no GitHub.

---

## 🧪 Ambiente Utilizado
- **Kali Linux** (máquina atacante)
- **Metasploitable 2** (máquina alvo)

---

## 🔍 Cenários de Teste
### 1. Força Bruta em FTP
- Identificação do serviço
- Wordlist personalizada
- Tentativas de autenticação com Medusa
- Reflexões sobre risco e mitigação


---

## 📁 Estrutura do Repositório
```
|-- README.md
|-- images/
  |-- 01-ping.png
  |-- 02-nmap.png
  |-- 03-medusa-ftp.png
  |-- 04-ftp-login.png
|wordlist
  |-- users.txt
  |-- pass.txt 
```

---

## 🛡️ Boas Práticas & Mitigações
- Uso de MFA
- Políticas de senhas fortes
- Rate limiting e captura de tentativas
- Remoção de serviços não utilizados
- Substituição de protocolos inseguros

---

## 📚 Autor
**Thiago Silva**

Projeto desenvolvido para o bootcamp **Santander - Cibersegurança do Zero à Prática (DIO)**.
