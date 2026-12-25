# HubTrack

HubTrack é um software utilitário portátil desenvolvido pela **MProgram Corp.** com o intuito de centralizar o diagnóstico, gerenciamento e segurança de portas USB e dispositivos de armazenamento no Windows, reunindo inspeção de topologia e saúde do link USB, comparação e dump de descritores, limpeza de dispositivos e portas COM fantasmas (`ComDB`), detector de travas e ejeção segura, saúde S.M.A.R.T. com benchmark de disco, monitor serial, controle de energia e proteção USB Guard em uma interface gráfica moderna e responsiva.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit). *(Obs: Em outras versões do Windows, o HubTrack não foi testado!)*
- **Permissões**: Funciona normalmente em modo de usuário padrão; quando uma ação administrativa for necessária, o aplicativo oferece a elevação sob demanda via UAC.

O HubTrack é um executável nativo e 100% portátil, sem dependências externas, sem instalador e sem gerar arquivos residuais ao lado do `.exe`.

---

## Funcionalidades

### Dispositivos & Portas USB
- **Mapa em Tempo Real**: Lista todos os dispositivos USB conectados com `VID:PID`, porta física, velocidade negociada, status de saúde do link, orçamento de energia (`mA`) e detecção automática de gargalos.
- **Monitor de Saúde do Link & Quedas Intermitentes**: Detecta desconexões/reconexões repetidas (janelas de 1m, 10m e 1h), falhas de enumeração, sobrecorrente, falta de energia e erros de driver PnP com diagnóstico da causa provável e registro de eventos recentes.
- **Comparador Antes vs. Depois (Snapshot)**: Capture um snapshot base para identificar instantaneamente dispositivos conectados, removidos ou que mudaram de porta/velocidade.
- **Inspeção e Ações na Porta**: Visualize configurações, interfaces, endpoints e driver PnP, com opções diretas para **Reiniciar Porta (Cycle Port)**, **Re-enumerar / Destravar**, **Reiniciar Driver PnP**, **Comparar (Lado A / B)** e **Ejetar Unidade**.

### Comparar Descritores
- **Diff Lado a Lado**: Compare dois dispositivos USB conectados ou snapshots JSON salvos antes/depois de atualizações de firmware, com resumo de campos alterados, adicionados, removidos, iguais e filtro para exibir apenas diferenças.
- **Relatório Completo (Texto)**: Visualize o dump detalhado de descritores (incluindo BOS, interfaces e endpoints) com botões para **Copiar Dump** ou **Salvar `.TXT`**.
- **Comparação Hex (Bytes)**: Inspecione diferenças byte a byte nos descritores brutos entre os lados A e B.
- **Snapshots JSON**: Salve e carregue snapshots de descritores em JSON, com ações rápidas para inverter ou limpar a seleção.

### Histórico & Fantasmas USB
- **Gestão Completa do Registro USB e Serial**: Exibe dispositivos conectados e desconectados ("fantasmas") das classes USB, `FTDIBUS` e `Ports`, com filtro específico para **Apenas COM Fantasmas**.
- **Auditor e Limpador de Portas COM (`ComDB`)**: Identifica numerações COM reservadas, ativas e órfãs (ex.: `COM15`, `COM25`) no Registro `COM Name Arbiter` e libera apenas portas inativas com **backup binário obrigatório** em `%LOCALAPPDATA%\HubTrack\backups`.
- **Limpeza Segura em Massa**: Seleção automática de fantasmas seguros com proteção contra desinstalação acidental de controladores raiz (`Protegido`) e periféricos de entrada ativos (`Entrada`).
- **Ações em Lote**: Habilite, desabilite ou desinstale múltiplos dispositivos com confirmação explícita de segurança.

### Travas & Ejeção Segura
- **Unidades USB Ejetáveis**: Lista automaticamente pendrives e HDs externos conectados com ações em 1 clique para **Escanear Travas** ou **Ejetar com Segurança**.
- **Detector de Travas de Arquivos e Volumes**: Identifica quais processos estão bloqueando um arquivo, pasta ou unidade (`PID` e nome do processo) e permite encerrá-los para liberar a exclusão ou ejeção.

### Discos (S.M.A.R.T. & Benchmark)
- **Painel S.M.A.R.T. Automático**: Consulta imediata da saúde do disco (NVMe, SATA e USB), temperatura, total de dados lidos/escritos, horas ligado, ciclos de energia e atributos traduzidos.
- **Benchmark de Velocidade (Multithread)**: Teste não destrutivo com Direct I/O (`16 MB` a `256 MB`) em janela flutuante com acompanhamento passo a passo de leitura/escrita sequencial e aleatória 4K (`MB/s` e `IOPS`).

### Portas COM & Serial
- **Descoberta de Portas Seriais**: Detecta automaticamente adaptadores USB-Serial, Arduino, ESP32 com `VID:PID` e driver.
- **Mini Serial Monitor Embutido**: Conecte, visualize logs em tempo real e envie comandos seriais com seleção de Baud Rate (`9600` até `921600`).

### Energia & Wake-on-USB
- **Controle de Wake-on-USB**: Consulta ao vivo via `powercfg` os dispositivos com permissão para acordar o computador da suspensão e permite ativar ou desativar individualmente.
- **USB Selective Suspend**: Gerencie a suspensão seletiva de energia por dispositivo USB conectado.

### Áudio & Vídeo (Isócrono)
- **Diagnóstico de Banda Isócrona**: Identifica webcams (`UVC`) e interfaces de áudio (`UAC`) que utilizam endpoints isócronos e alerta em caso de contenção de banda no mesmo Hub/Controlador.

### Segurança USB Guard
- **Políticas Corporativas do Windows (HKLM)**: Ative ou desative rapidamente `USBSTOR` (armazenamento USB), `WriteProtect` (somente leitura) e políticas GPO para removíveis.
- **Lista de Permissão / Bloqueio & Auditoria**: Controle dispositivos confiáveis e bloqueios por Hardware ID, acompanhe o histórico de auditoria e exporte relatórios completos em **JSON** ou **HTML**.

---

## Como usar

1. Faça o download do [HubTrack v1.1.0](https://github.com/MProgramCorp/HubTrack/releases/tag/v1.1.0) (versão mais recente).
2. Execute diretamente o arquivo `HubTrack.exe` — não requer instalação.
3. Navegue pelos módulos no menu lateral esquerdo e utilize as ações contextuais no painel direito.

---

## Sugestões e Relato de Problemas

Feedbacks para o projeto são sempre bem-vindos! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova funcionalidade.
2. Envie um **Pull Request** com suas alterações.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Todos os direitos reservados à **MProgram Corp.**

## Notas de Lançamento

Acompanhe o histórico completo de versões na aba [Releases](https://github.com/MProgramCorp/HubTrack/releases) do HubTrack.

---

Agradecemos pelo seu apoio contínuo ao **HubTrack**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
