# 🛡️ Oracle Cloud ARM Sniper (100% Pure Rust Engine)

Sniper autônomo e de alta performance escrito **100% em Rust (Zero-GC, ~2 MB RAM)** para provisionamento automático de instâncias **Always Free ARM Ampere A1** (`VM.Standard.A1.Flex`) na Oracle Cloud Infrastructure (OCI).

Configurado para capturar instâncias de potência máxima:
- **2 OCPUs** (Ampere Altra aarch64)
- **12 GB de Memória RAM**
- **200 GB de Volume de Inicialização SSD NVMe**
- **IP Público Dedicado**
- **Ubuntu Minimal ARM**

---

## 🎯 Por que esta aplicação existe?

A Oracle disponibiliza gratuitamente até 4 OCPUs e 24 GB de RAM no programa *Always Free*. No entanto, a capacidade física de servidores ARM nos datacenters (como São Paulo e Ashburn) frequentemente atinge 100% de ocupação (`Out of host capacity`).

Esta aplicação opera como um **sniper contínuo e inteligente** que:
1. **Zero Dependências Externas**: Não requer interpretador Python, nem o SDK lento e pesado da Oracle. Assina as requisições HTTP REST diretamente em Rust com RSA-SHA256 (RFC 3447 / OCI Header Signature v1).
2. **Jitter Dinâmico Antidetecção**: Intervalos randômicos entre 65s e 110s para respeitar as diretrizes da API e evitar bloqueios por *TooManyRequests* (HTTP 429).
3. **Consumo Quase Nulo**: Ocupa menos de 2 MB de RAM, ideal para rodar 24/7 em qualquer máquina ou VPS de background.
4. **Telemetria em Tempo Real**: Atualiza automaticamente o estado das tentativas no arquivo de status consumido pelo **Dashboard Web no GitHub Pages**.

---

## 📂 Estrutura do Projeto

```text
oracle-arm-sniper/
├── Cargo.toml                  # Manifesto e dependências Rust
├── README.md                   # Documentação oficial
├── src/
│   └── main.rs                 # Motor Rust: OciSigner nativo, loop sniper & telemetria
└── docs/
    ├── index.html              # Dashboard Web responsivo
    └── sniper-status.json      # Telemetria ao vivo consumida pela página
```

---

## 🚀 Como Configurar e Executar

### 1. Pré-requisitos
- **Rust & Cargo** instalados ([rustup.rs](https://rustup.rs/)).
- Chave de API da Oracle Cloud gerada no console da OCI (arquivo `.pem`).

### 2. Configuração das Credenciais e Parâmetros
Abra o arquivo [`src/main.rs`](src/main.rs) e verifique os parâmetros da sua conta na estrutura `RegionConfig`:

- `tenancy_id`: OCID da sua Tenancy (Compartment raiz).
- `user_id`: OCID do seu Usuário na OCI.
- `fingerprint`: Fingerprint da chave API cadastrada.
- `key_path`: Caminho absoluto para a chave privada `.pem` (ex: `C:\Users\kbell\.oci\saopaulo_key.pem` no Windows ou `/home/ubuntu/.oci/saopaulo_key.pem` no Linux).
- `subnet_id`: OCID da Subnet pública da sua VCN.
- `image_id`: OCID da imagem do Ubuntu ARM na sua região.
- `ssh_key`: Sua chave pública SSH (`id_rsa.pub` ou similar).

> [!IMPORTANT]
> A chave privada `.pem` deve ter permissões restritas. No Linux: `chmod 600 ~/.oci/*.pem`.

---

### 3. Executando em Desenvolvimento

Para rodar diretamente via Cargo:

```bash
cargo run
```

---

### 4. Compilando para Produção (Alta Performance)

Para gerar o binário otimizado, sem símbolos de depuração e com tamanho reduzido:

```bash
cargo build --release
```

O executável binário final estará em:
- **Windows**: `target/release/oracle-arm-sniper.exe`
- **Linux**: `target/release/oracle-arm-sniper`

---

### 5. Como Rodar 24/7 em VPS Linux (Systemd)

Para manter o sniper operando 24 horas por dia sem interrupções em uma VPS:

1. Compile o binário no Linux (`cargo build --release`).
2. Crie a unidade de serviço:
   ```bash
   sudo nano /etc/systemd/system/oracle-sniper.service
   ```

3. Adicione o conteúdo abaixo (ajuste os caminhos se necessário):
   ```ini
   [Unit]
   Description=Oracle ARM Sniper (100% Rust)
   After=network.target

   [Service]
   Type=simple
   User=ubuntu
   WorkingDirectory=/home/ubuntu/oracle-arm-sniper
   ExecStart=/home/ubuntu/oracle-arm-sniper/target/release/oracle-arm-sniper
   Restart=always
   RestartSec=15

   [Install]
   WantedBy=multi-user.target
   ```

4. Ative e inicie o serviço:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now oracle-sniper
   sudo systemctl status oracle-sniper
   ```

5. Para acompanhar os logs em tempo real:
   ```bash
   journalctl -u oracle-sniper -f
   ```

---

## 🌐 Acompanhamento via Web (GitHub Pages)

O sniper salva o status das tentativas em `docs/sniper-status.json`. Você pode acompanhar o painel interativo diretamente pelo GitHub Pages:

👉 **[https://kbelludoo.github.io/oracle-arm-sniper/](https://kbelludoo.github.io/oracle-arm-sniper/)**

O painel recarrega automaticamente a cada 10 segundos, exibindo:
- Status da região e contador de tentativas.
- Timestamp da última verificação e tempo decorrido.
- Respostas da API da Oracle (capacidade esgotada / 429 rate limit / sucesso).
- Dados da instância criada (IP público alocado).
