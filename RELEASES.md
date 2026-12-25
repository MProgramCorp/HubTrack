# Releases

## [Versão 1.1.0](https://github.com/MProgramCorp/HubTrack/releases/tag/v1.1.0)
*Versão mais recente do HubTrack*

### Novidades e Melhorias

- **Comparador & Dump de Descritores**: Nova aba para comparar dois dispositivos USB conectados ou snapshots JSON (antes/depois de atualizações de firmware) lado a lado, gerar relatórios completos em texto (copiar / salvar `.TXT`) e inspecionar diferenças byte a byte nos descritores brutos.
- **Saúde do Link & Quedas Intermitentes**: Nova coluna **Saúde** e painel de eventos recentes em **Dispositivos & Portas**, detectando desconexões repetidas (1m, 10m e 1h), falhas de enumeração, sobrecorrente, falta de energia e erros de driver PnP com causa provável.
- **Limpador de Portas COM Fantasma & `ComDB`**: Inclusão das classes `FTDIBUS` e `Ports` no histórico, filtro **Apenas COM Fantasmas**, auditoria do Registro `COM Name Arbiter\ComDB` e liberação de portas órfãs com backup binário automático em `%LOCALAPPDATA%\HubTrack\backups`.

## Funcionalidades:

- **Dispositivos & Portas USB**: Mapeamento em tempo real de todos os dispositivos USB com `VID:PID`, porta física, velocidade negociada, saúde do link, orçamento de energia (`mA`), detecção de gargalos, eventos recentes de queda/falha, comparador de snapshot (antes vs. depois), reinício de porta (*Cycle Port*), reenumeração de nó USB (`CM_Reenumerate_DevNode`) e reinício de driver PnP.
- **Comparar Descritores**: Diff lado a lado entre dispositivos conectados ou snapshots JSON, relatório completo em texto (copiar / salvar `.TXT`) e comparação hex byte a byte dos descritores brutos.
- **Histórico & Fantasmas USB**: Listagem completa de dispositivos conectados e desconectados (USB, `FTDIBUS` e `Ports`), filtro de portas COM fantasmas, auditoria/limpeza segura de `ComDB` com backup obrigatório, seleção automática de fantasmas seguros e ações em massa protegidas contra remoção acidental de hubs raiz e periféricos de entrada.
- **Travas & Ejeção Segura**: Detecção automática de unidades USB ejetáveis com ações de 1 clique, além de scanner de travas de arquivos, pastas e volumes para identificar e encerrar processos bloqueando handles.
- **Discos (S.M.A.R.T. & Benchmark)**: Painel S.M.A.R.T. automático (NVMe, SATA e USB) com saúde, temperatura, total lido/escrito, horas ligado e atributos traduzidos, além de benchmark não destrutivo multithread com Direct I/O (`SEQ1M` e `RND4K` em `MB/s` e `IOPS`).
- **Portas COM & Serial**: Detecção automática de adaptadores USB-Serial (Arduino, ESP32) com Mini Serial Monitor embutido (`9600` até `921600` baud).
- **Energia & Wake-on-USB**: Consulta e controle em tempo real de dispositivos com permissão para acordar o computador (`powercfg`) e gerenciamento de *USB Selective Suspend* por dispositivo.
- **Áudio & Vídeo (Isócrono)**: Diagnóstico de webcams (`UVC`) e interfaces de áudio (`UAC`) em endpoints isócronos com alerta de contenção de banda no mesmo Hub/Controlador.
- **Segurança USB Guard**: Gestão de políticas do Windows (`USBSTOR`, `WriteProtect`, GPO removíveis), Lista de Permissão / Lista de Bloqueio por Hardware ID, histórico de auditoria e exportação de relatórios USB em **JSON** e **HTML**.

## Verificação de Integridade & Segurança

- **Arquivo:** `HubTrack.exe`
- **SHA-256:** `e15953c2963b58d0b980ab9cb191564a324c61f3f42709a399f89b1aa1edac03`
- **Análise VirusTotal:** [Ver relatório completo no VirusTotal](https://www.virustotal.com/gui/file/e15953c2963b58d0b980ab9cb191564a324c61f3f42709a399f89b1aa1edac03)

Agradecemos pelo seu apoio contínuo ao HubTrack. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou feedback, entre em contato conosco. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.

## [Versão 1.0.0](https://github.com/MProgramCorp/HubTrack/releases/tag/v1.0.0)

### Arquitetura

- **Elevação UAC sob Demanda**: Executa normalmente em modo padrão e solicita elevação administrativa via popup dedicado apenas quando uma operação de sistema realmente exigir privilégios de Administrador.
- **Verificação Automática de Atualizações**: Consulta assíncrona em segundo plano no GitHub para notificar quando houver uma nova versão disponível.

## Funcionalidades:

- **Topologia & Descritores USB**: Mapeamento em tempo real de todos os dispositivos USB com `VID:PID`, porta física, velocidade negociada, orçamento de energia (`mA`), detecção de gargalos, comparador de snapshot (antes vs. depois), reinício de porta (*Cycle Port*) e reinício de driver PnP.
- **Histórico & Fantasmas USB**: Listagem completa de dispositivos conectados e desconectados registrados no Windows, com seleção automática de fantasmas seguros e ações em massa (habilitar, desabilitar e desinstalar) protegidas contra remoção acidental de hubs raiz e periféricos de entrada.
- **Travas & Ejeção Segura**: Detecção automática de unidades USB ejetáveis com ações de 1 clique, além de scanner de travas de arquivos, pastas e volumes para identificar e encerrar processos bloqueando handles.
- **Discos (S.M.A.R.T. & Benchmark)**: Painel S.M.A.R.T. automático (NVMe, SATA e USB) com saúde, temperatura, total lido/escrito, horas ligado e atributos traduzidos, além de benchmark não destrutivo multithread com Direct I/O (`SEQ1M` e `RND4K` em `MB/s` e `IOPS`).
- **Portas COM & Serial**: Detecção automática de adaptadores USB-Serial (`FTDI`, `CH340`, `CP210x`, Arduino, ESP32) com Mini Serial Monitor embutido (`9600` até `921600` baud).
- **Energia & Wake-on-USB**: Consulta e controle em tempo real de dispositivos com permissão para acordar o computador (`powercfg`) e gerenciamento de *USB Selective Suspend* por dispositivo.
- **Áudio & Vídeo (Isócrono)**: Diagnóstico de webcams (`UVC`) e interfaces de áudio (`UAC`) em endpoints isócronos com alerta de contenção de banda no mesmo Hub/Controlador.
- **Segurança USB Guard**: Gestão de políticas do Windows (`USBSTOR`, `WriteProtect`, GPO removíveis), Allowlist/Blocklist por Hardware ID, histórico de auditoria e exportação de relatórios USB em **JSON** e **HTML**.

## Verificação de Integridade & Segurança

- **Arquivo:** `HubTrack.exe`
- **SHA-256:** `d41e5ac66c078889f9962ef22a6c97bcb7a1dd7ae3df9a44ddfb44990aeaf2799`
- **Análise VirusTotal:** [Ver relatório completo no VirusTotal](https://www.virustotal.com/gui/file/d41e5ac66c07889f9962ef22a6c97bcb7a1dd7ae3df9a44ddfb44990aeaf2799)

Agradecemos pelo seu apoio contínuo ao HubTrack. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou feedback, entre em contato conosco. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.
