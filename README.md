# Como usar — Ataque Controlado SMB (Kali → Metasploitable 2)

## Pré-requisitos

- Kali Linux com `nmap`, `medusa` e `smbclient` instalados (já vêm por padrão)
- Python 3 instalado (já vem por padrão no Kali)
- VM do Metasploitable 2 rodando na mesma rede isolada (host-only/NAT interna)

## Passo a passo

1. **Copie a pasta inteira** (`smb_attack_project/`) para o Kali Linux, por exemplo:
   ```
   /home/kali/smb_attack_project/
   ```

2. **Descubra o IP do Metasploitable 2** (se ainda não souber):
   ```bash
   sudo netdiscover -r 192.168.X.0/24
   ```

3. **Entre na pasta do projeto:**
   ```bash
   cd smb_attack_project
   ```

4. **Rode o script**, passando o IP do alvo:
   ```bash
   python3 run_attack.py <IP_DO_METASPLOITABLE>
   ```
   Exemplo:
   ```bash
   python3 run_attack.py 192.168.56.102
   ```

5. **Acompanhe a saída no terminal.** O script faz tudo automaticamente, em ordem:
   - `[1/4]` Varredura com Nmap (confirma que a porta SMB está aberta)
   - `[2/4]` Ataque de força bruta com Medusa usando `users.txt` e `passwords.txt`
   - `[3/4]` Extração da credencial encontrada
   - `[4/4]` Validação do acesso com `smbclient`, listando os compartilhamentos

6. Ao final, um arquivo de log é salvo na própria pasta, no formato:
   ```
   medusa_result_AAAAMMDD_HHMMSS.log
   ```
   Use esse log como evidência no relatório.

## Arquivos da pasta

| Arquivo | Para que serve |
|---|---|
| `run_attack.py` | Script principal — roda o ataque do início ao fim |
| `users.txt` | Lista de usuários testados pelo Medusa |
| `passwords.txt` | Lista de senhas testadas pelo Medusa |
| `Relatorio_Ataque_SMB.docx` | Relatório técnico pronto para entrega |

## Personalizando

- Quer testar outros usuários/senhas? Basta editar `users.txt` e `passwords.txt` (um por linha).
- Quer mais paralelismo? Abra `run_attack.py` e troque o `"-t", "4"` por outro número de threads.

## Importante

Use apenas contra VMs de laboratório que você tem autorização para testar (como o Metasploitable 2). Nunca execute contra redes ou sistemas de terceiros.
