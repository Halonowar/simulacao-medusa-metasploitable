# Simulação de Ataque de Força Bruta com Medusa (Kali Linux + Metasploitable 2)

> **Aviso Ético:** Este projeto foi executado exclusivamente em ambiente de laboratório local e isolado, utilizando a máquina virtual intencionalmente vulnerável Metasploitable 2 (`metasploitable-linux-2.0.0`) para fins educacionais e de estudo em segurança defensiva.

---

## 1. Objetivo
Demonstrar, em ambiente controlado, como ataques de força bruta exploram credenciais padrão ou senhas fracas em serviços de rede (como FTP e SSH) utilizando a ferramenta **Medusa** no **Kali Linux**, documentando cada etapa com evidências visuais e apresentando medidas de mitigação.

---

## 2. Ambiente Utilizado
- **Virtualizador:** Oracle VirtualBox 7.2.22
- **Rede:** Host-Only (`VirtualBox Host-Only Ethernet Adapter`, faixa `192.168.56.0/24`) — ambiente isolado da internet
- **Máquina Atacante:** Kali Linux (`kali-linux-2026.3-virtualbox-amd64` — IP: `192.168.56.102`)
- **Máquina Alvo:** Metasploitable Linux 2.0.0 (`Metasploitable 2` — IP: `192.168.56.101`)
- **Ferramentas:** Nmap, Medusa

![Configuração de Rede das VMs](prints/01-config-rede.png)

---

## 3. Passo a Passo Executado

### 3.1 Identificação do Alvo (Metasploitable 2)
Após inicializar a VM **Metasploitable 2** e realizar login com as credenciais padrão do laboratório (`msfadmin` / `msfadmin`), foi verificado o endereço IP na rede isolada Host-Only:

```bash
ifconfig
```

- **IP obtido pelo alvo:** `192.168.56.101`

![IP do Metasploitable](prints/02-ip-metasploitable.png)

---

### 3.2 Reconhecimento de Serviços (Nmap)
A partir do **Kali Linux**, foi testada a conectividade com o alvo (`ping`) e realizado um escaneamento de portas e serviços ativos com o Nmap:

```bash
ping -c 4 192.168.56.101
nmap -sV 192.168.56.101
```

Principais serviços observados na varredura do laboratório (`14.70s`, host `192.168.56.101` ativo):
- `80/tcp` — HTTP (`Apache httpd 2.2.8`)
- `139/tcp` e `445/tcp` — SMB (`Samba smbd 3.X - 4.X`)
- `2121/tcp` — FTP (`ProFTPD 1.3.1`)
- `3306/tcp` — MySQL (`MySQL 5.0.51a-3ubuntu5`)
- `5432/tcp` — PostgreSQL (`PostgreSQL DB 8.3.0 - 8.3.7`)
- `5900/tcp` — VNC (`protocol 3.3`)
- `8180/tcp` — HTTP (`Apache Tomcat/Coyote JSP engine 1.1`)

![Resultado do Nmap](prints/03-nmap-servicos.png)

---

### 3.3 Criação das Wordlists de Teste
No Kali Linux, foram criadas pequenas listas controladas de usuários (`usuarios.txt`) e senhas (`senhas.txt`) para demonstrar o funcionamento do teste de força bruta no laboratório:

```bash
mkdir -p ~/lab-medusa && cd ~/lab-medusa
printf "admin\nroot\nmsfadmin\nuser\n" > usuarios.txt
printf "123456\nadmin\npassword\nmsfadmin\n" > senhas.txt
cat usuarios.txt
cat senhas.txt
```

![Wordlists utilizadas](prints/04-wordlists.png)

---

### 3.4 Execução do Medusa
Com as wordlists preparadas, foi executado o Medusa contra o serviço **FTP** do Metasploitable 2:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 4
```

**Parâmetros utilizados:**
- `-h`: IP do host alvo no laboratório (`192.168.56.101`)
- `-U`: arquivo com a lista de usuários (`usuarios.txt`)
- `-P`: arquivo com a lista de senhas (`senhas.txt`)
- `-M`: módulo do protocolo testado (`ftp`)
- `-t`: número de tentativas simultâneas (`4` threads)

Resultado encontrado pelo Medusa:
```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

![Execução do Medusa](prints/05-medusa-execucao.png)

---

### 3.5 Validação do Resultado
Após o Medusa identificar a combinação válida (`[SUCCESS]`), o acesso foi validado via **FTP** no ambiente de laboratório para comprovar o impacto da vulnerabilidade:

```bash
ftp 192.168.56.101
```

Com o usuário `msfadmin` e senha `msfadmin`, o servidor respondeu `230 Login successful.` (`vsFTPd 2.3.4`) e permitiu listar o diretório remoto com o comando `ls` (exibindo o diretório `vulnerable`).

![Acesso validado](prints/06-acesso-validado.png)

---

## 4. Conclusão e Medidas de Mitigação
A simulação demonstrou na prática como credenciais padrão e senhas fracas permitem que ferramentas automatizadas obtenham acesso não autorizado a serviços de rede em poucos segundos.

Para mitigar ataques de força bruta em ambientes reais de produção, recomenda-se:
1. **Alterar imediatamente credenciais padrão** e exigir política de senhas fortes e únicas.
2. **Autenticação por chave criptográfica** (em servidores SSH), desabilitando a autenticação por senha.
3. **Bloqueio automático após falhas repetidas** (ex.: **Fail2ban**) e limitação de taxa (*rate limiting*) em firewall.
4. **Desativar serviços legados e sem criptografia** (como Telnet e FTP simples), substituindo-os por alternativas seguras (como SFTP/SSH).
5. **Monitoramento e alertas de logs** para detectar picos de tentativas de login malsucedidas.
