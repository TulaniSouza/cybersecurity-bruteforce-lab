# Relatório de Auditoria de Segurança: Ataques de Força Bruta
**Projeto Acadêmico - Formação Cybersecurity (DIO / Riachuelo)**

**Autora:** Tulani Souza  
**Instrutora:** Isadora Ferrão  
**Data:** 02 Abril de 2026

## 1. Introdução
Este projeto documenta a simulação de ataques de força bruta em um ambiente controlado, visando avaliar a resiliência de serviços críticos e validar a eficácia de ferramentas de auditoria. O laboratório foi estruturado utilizando Kali Linux como estação de ataque e Metasploitable 2 como alvo vulnerável.

## 2. Cenário de Teste
- **Estação Atacante:** Kali Linux (Rolling Edition)
- **Alvo:** Metasploitable 2
- **Conectividade:** Rede Interna (Host-only) isolada via VirtualBox.
- **Vetores de Ataque:** Auditoria nos protocolos FTP (21), SMB (445) e HTTP (80).

## 3. Metodologia e Execução

### 3.1. Auditoria de Serviço FTP (Porta 21)
A análise iniciou-se com a tentativa de acesso manual e posterior automação via ferramenta Medusa para identificar vulnerabilidades de autenticação.

- **Fase 1 (Manual):** Identificação do banner do serviço (`vsFTPd 2.3.4`) e tentativa de login administrativo negada, validando a presença de controle de acesso básico.
> ![Tentativa Negada](image/ftp.png)

- **Fase 2 (Automação):** Execução de ataque de dicionário visando a credencial administrativa.
- **Comando:** `medusa -h 192.168.56.102 -u users.txt -P pass.txt -M ftp`
- **Resultado:** Identificação da credencial `msfadmin:msfadmin` com sucesso.
- **Validação:** Acesso confirmado via terminal, demonstrando a exposição total do diretório de arquivos.
> ![Sucesso Medusa FTP](image/Medusa+FTP.png)

### 3.2. Password Spraying em SMB (Porta 445)
Simulação de ataque de pulverização de senhas contra o serviço SMB (Samba), testando contas conhecidas contra uma wordlist de baixa complexidade.

- **Comando:** `medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt`
- **Análise Técnica:** O sistema permitiu a enumeração e validação da conta `msfadmin` com privilégios de nível ADMIN$, evidenciando a ausência de políticas de bloqueio (Lockout Policy).
> ![Evidência SMB](image/medusa-h.png)

### 3.3. Automação de Credenciais via HTTP (DVWA)
Auditoria de segurança em aplicação web para identificar a suscetibilidade de formulários de login a ataques de força bruta.

- **Configuração:** Definição de parâmetros de formulário e strings de erro para controle de fluxo do Medusa.
- **Resultado:** Identificação de múltiplas credenciais válidas em tempo reduzido.
> ![Evidência Web](image/ResultadodeMedusa.png)

## 4. Plano de Mitigação e Hardening
Com base nos achados, recomenda-se a implementação imediata dos seguintes controles:

1. **Gestão de Identidades:** Implementação de Política de Senhas Fortes e uso obrigatório de Autenticação Multifator (MFA).
2. **Segurança de Rede:** Desativação do protocolo FTP em favor de alternativas criptografadas (SFTP/SSH) e segmentação de rede via Firewall.
3. **Defesa Ativa:** Implementação de soluções de IPS (Intrusion Prevention System) e ferramentas como Fail2Ban para bloqueio automático de IPs com múltiplas falhas de autenticação.
4. **Monitoramento:** Configuração de alertas de log para tentativas excessivas de login em serviços críticos.

## 5. Conclusão
A auditoria comprovou que a ausência de mecanismos de proteção contra automação de ataques compromete a integridade do ambiente em segundos. Este relatório reforça a necessidade de uma abordagem de "Defesa em Profundidade" para mitigar riscos de intrusão e exfiltração de dados.