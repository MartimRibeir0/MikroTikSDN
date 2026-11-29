# MikroTikSDN

Aplicação Windows Forms para gerir vários routers **MikroTik** a partir de um único painel, através da **REST API do RouterOS v7**. Permite consultar e alterar a configuração de rede sem abrir o WinBox ou a consola de cada equipamento.

Trabalho Laboratorial nº 1 (TL1) da unidade curricular de **Laboratório de Tecnologias de Informação (LTI)**, Engenharia Informática, Politécnico de Leiria, 2025/26.

| Autor | Número |
| :--- | :--- |
| Martim Ribeiro | 2231018 |
| Fábio Nunes | 2231014 |

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Requisitos](#requisitos)
- [Preparar o router](#preparar-o-router)
- [Executar](#executar)
- [Utilização](#utilização)
- [Endpoints do RouterOS usados](#endpoints-do-routeros-usados)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Segurança](#segurança)

---

## Funcionalidades

| Separador | O que permite |
| :--- | :--- |
| **Dispositivos** | Adicionar, editar e remover routers (nome, host, porta, HTTP/HTTPS, credenciais) e alternar entre eles |
| **Interfaces** | Listar todas as interfaces, ver o estado e ativar ou desativar |
| **Wireless** | Configurar interfaces sem fios (SSID, modo, perfil de segurança) e gerir perfis de segurança (WPA/WPA2) |
| **Bridge** | Criar, editar e remover bridges, ativar VLAN filtering e gerir as portas associadas |
| **IP** | Listar, criar, editar e remover endereços IP |
| **Rotas** | Listar, criar, editar e remover rotas estáticas |
| **DHCP** | Gerir servidores DHCP e as respetivas redes |
| **Pools** | Gerir pools de endereços IP |
| **DNS** | Alterar servidores DNS e pedidos remotos, limpar a cache e gerir entradas estáticas |
| **WireGuard** | Gerir interfaces e peers, gerar chaves no cliente, assistente de VPN rápida, exportar ficheiro `.conf` e código QR do cliente |
| **Sistema** | Modelo, versão do RouterOS, uptime, carga de CPU e memória livre |

### Assistente de VPN WireGuard

Num só passo, o assistente:

1. Cria a interface WireGuard no router.
2. Atribui o endereço IP do túnel.
3. Cria a regra NAT (masquerade) para o tráfego da VPN.
4. Adiciona o peer do cliente com chaves geradas localmente (Curve25519).
5. Gera a configuração do cliente, pronta a guardar como `.conf` ou a ler por código QR.

O endpoint do cliente pode ser preenchido automaticamente com o nome DNS do **MikroTik Cloud** (`/ip/cloud`), se o DDNS estiver ativo no router.

---

## Arquitetura

```text
  MainForm (separadores)
        │
        ▼
  Panels (um painel por área)
        │
        ▼
  Services (InterfaceService, WirelessService, BridgeService, IpService,
            RoutingService, DhcpService, DnsService, WireGuardService)
        │
        ▼
  MikroTikClient ── HTTP(S) + Basic Auth ──► REST API do RouterOS (/rest/...)
```

- `DeviceManager` guarda a lista de routers e mantém um `MikroTikClient` por dispositivo.
- `MikroTikClient` faz os pedidos `GET`, `PUT` (criar), `PATCH` (alterar), `POST` (comandos) e `DELETE`, e converte os erros da API em `MikroTikApiException`.

---

## Tecnologias

- C# e .NET 8 (Windows Forms)
- [Newtonsoft.Json](https://www.newtonsoft.com/json) 13: serialização dos pedidos e respostas
- [Chaos.NaCl.Standard](https://www.nuget.org/packages/Chaos.NaCl.Standard): geração de chaves Curve25519 do WireGuard

---

## Requisitos

- Windows com [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Router MikroTik com **RouterOS 7.1 ou superior** (a REST API só existe a partir desta versão)
- Serviço `www` (HTTP) ou `www-ssl` (HTTPS) ativo no router

---

## Preparar o router

No terminal do router (WinBox ou SSH):

```routeros
# HTTP (porta 80)
/ip service enable www

# ou HTTPS (porta 443), com certificado autoassinado
/certificate add name=local-cert common-name=router
/certificate sign local-cert
/ip service set www-ssl certificate=local-cert disabled=no
```

Para testar a API: `curl -k -u admin:<password> https://<ip-do-router>/rest/system/resource`

---

## Executar

```bash
git clone https://github.com/MartimRibeir0/MikroTikSDN.git
cd MikroTikSDN
dotnet run --project MikroTikSDN.csproj
```

Ou abrir `MikroTikSDN.sln` no Visual Studio e carregar em **Start**.

---

## Utilização

1. Adicionar um dispositivo: nome, IP, utilizador, palavra-passe e protocolo. Com porta `0` a aplicação usa a porta padrão (443 em HTTPS, 80 em HTTP).
2. Escolher o dispositivo na lista do topo. A barra de estado indica se a ligação teve sucesso.
3. Navegar pelos separadores. Cada separador carrega os dados do router quando é aberto.

---

## Endpoints do RouterOS usados

| Área | Caminho REST |
| :--- | :--- |
| Interfaces | `/interface` |
| Wireless | `/interface/wireless`, `/interface/wireless/security-profiles` |
| Bridge | `/interface/bridge`, `/interface/bridge/port` |
| IP | `/ip/address` |
| Rotas | `/ip/route` |
| DHCP | `/ip/dhcp-server`, `/ip/dhcp-server/network`, `/ip/pool` |
| DNS | `/ip/dns`, `/ip/dns/set`, `/ip/dns/cache/flush`, `/ip/dns/static` |
| WireGuard | `/interface/wireguard`, `/interface/wireguard/peers`, `/ip/firewall/nat` |
| Sistema | `/system/resource`, `/ip/cloud` |

---

## Estrutura do projeto

```text
Api/MikroTikClient.cs         Cliente HTTP da REST API e MikroTikApiException
Services/Services.cs          Serviços por área (interfaces, wireless, bridge, IP, rotas, DHCP, DNS, WireGuard)
Models/MikroTikModels.cs      Modelos dos recursos do RouterOS
Models/DeviceManager.cs       Dispositivos guardados e clientes ativos
Forms/MainForm.cs             Janela principal, lista de dispositivos e separadores
Forms/AddEditDeviceForm.cs    Formulário para adicionar ou editar um router
Forms/Panels.cs               Painéis e formulários de cada área
Program.cs                    Ponto de entrada
```

---

## Segurança

Projeto académico, pensado para uma rede de laboratório.

- Os dispositivos são guardados em `%APPDATA%\MikroTikSDN\devices.json`. As palavras-passe ficam **em texto simples** nesse ficheiro.
- A aplicação aceita qualquer certificado HTTPS, para funcionar com os certificados autoassinados dos routers.
- O código QR do WireGuard é gerado pelo serviço externo `api.qrserver.com`. A configuração enviada inclui a **chave privada do cliente**. Em produção, gerar o QR localmente.
