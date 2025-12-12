# 🚀 Guia de Deploy - Servidor Samba (SKYNET)

Este guia orienta a instalação do servidor de arquivos Samba em seu ambiente Ubuntu com aaPanel (IP: `192.168.29.71`).

## 📋 Pré-requisitos
*   Acesso SSH ao servidor (`root` ou usuário com `sudo`).
*   Docker e Docker Compose instalados.
*   SSD ou disco de dados montado no servidor.

---

## 🛠️ Passo 1: Preparar o Diretório de Dados

O arquivo de configuração está apontando para `/media/suporte/dados`. Você precisa garantir que este diretório exista e tenha as permissões corretas.

1.  **Acesse o servidor via SSH:**
    ```bash
    ssh root@192.168.29.71
    ```

2.  **Crie o diretório (se ainda não existir):**
    ```bash
    mkdir -p /media/suporte/dados
    ```
    *Nota: Se o seu SSD estiver montado em outro lugar, ajuste o arquivo `compose.yaml` ou crie um link simbólico.*

3.  **Ajuste as permissões (Opcional mas recomendado):**
    Para evitar problemas de gravação, você pode garantir que o diretório pertença ao usuário correto ou tenha permissões abertas (cuidado em produção):
    ```bash
    chmod -R 777 /media/suporte/dados
    ```

---

## 📦 Passo 2: Instalação do Projeto

1.  **Crie uma pasta para o projeto Samba:**
    ```bash
    mkdir -p /opt/samba-server
    cd /opt/samba-server
    ```

2.  **Transfira o arquivo `compose.yaml`:**
    Você pode criar o arquivo diretamente no servidor usando `nano` ou `vim`, colando o conteúdo do arquivo que preparamos:
    ```bash
    nano compose.yaml
    ```
    *(Cole o conteúdo e salve com CTRL+O, Enter, CTRL+X)*

3.  **Inicie o Serviço:**
    ```bash
    docker compose up -d
    ```

4.  **Verifique se está rodando:**
    ```bash
    docker compose ps
    ```
    O status deve estar como `Up`.

---

## 🛡️ Passo 3: Configuração de Firewall (aaPanel / UFW)

Como você usa aaPanel, é provável que haja um firewall ativo. Você precisa liberar as portas do Samba para que outros computadores na rede consigam acessar.

**Portas necessárias:**
*   **TCP 445** (SMB - Principal)
*   **TCP 139** (NetBIOS - Legado)

**No painel do aaPanel:**
1.  Vá em **Security**.
2.  Adicione uma regra para liberar a porta `445` (Protocolo: TCP).
3.  Adicione uma regra para liberar a porta `139` (Protocolo: TCP).

**Via terminal (se usar UFW):**
```bash
ufw allow 445/tcp
ufw allow 139/tcp
ufw reload
```

---

## 💻 Passo 4: Acessando os Arquivos

### No Windows
1.  Pressione `Win + R`.
2.  Digite: `\\192.168.29.71` e pressione Enter.
3.  Você verá a pasta **SKYNET**.
4.  Ao tentar abrir, será pedido usuário e senha.

**Credenciais:**
*   **Usuário:** `suporte`
*   **Senha:** `suporte123`

### Mapear Unidade de Rede (Opcional)
Para fixar como uma letra (ex: Z:):
1.  Abra "Este Computador".
2.  Clique em "Mapear unidade de rede".
3.  Pasta: `\\192.168.29.71\SKYNET`
4.  Marque "Conectar usando credenciais diferentes" se seu usuário do Windows for diferente de "suporte".

---

## ⚠️ Solução de Problemas Comuns

*   **Erro "Caminho de rede não encontrado":**
    *   Verifique se as portas 445/139 estão abertas no firewall do servidor.
    *   Tente pingar o servidor: `ping 192.168.29.71`.

*   **Erro de Permissão ao Salvar Arquivos:**
    *   Verifique as permissões da pasta `/media/suporte/dados` no servidor. O container precisa conseguir escrever nela.

*   **Logs do Container:**
    *   Se algo der errado, veja os logs: `docker compose logs -f`
