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

## 🔍 Cenário de Teste
### 1. Força Bruta em FTP

**1. Teste de conectividade**
Verificando se a máquina Kali (`192.168.56.103`) alcança o Metasploitable 2 (`192.168.56.102`) na rede Host-Only:
```bash
ping -c 3 192.168.56.102
```
![Teste de conectividade](images/01-ping.png)

**2. Varredura de portas e serviços**
Identificando as portas abertas e a versão do serviço FTP (`vsftpd 2.3.4` na porta `21`):
```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```
![Varredura Nmap](images/02-nmap.png)

**3. Ataque de força bruta com Medusa**
Usando as wordlists personalizadas (`users.txt` e `pass.txt`), o Medusa identificou a credencial `msfadmin` / `msfadmin`:
```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```
![Ataque com Medusa](images/03-medusa-ftp.png)

**4. Validação do acesso**
Confirmando o login no serviço FTP com a credencial descoberta (`230 Login successful.`):
```bash
ftp 192.168.56.102
```
![Login no FTP](images/04-ftp-login.png)

*O teste indica a importância da área de cibersegurança, pois o profissional desta área será capaz de proteger a empresa de eventuais ataques maliciosos.*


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
