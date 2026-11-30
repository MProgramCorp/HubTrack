# Releases

## [Versão 1.0.0](https://github.com/MProgramCorp/HubTrack/releases/tag/v1.0.0)
*Versão mais recente do HubTrack*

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
