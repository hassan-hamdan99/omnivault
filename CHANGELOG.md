# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/);
versões seguem [SemVer](https://semver.org/lang/pt-BR/).

## [1.2.0] — 2026-12-18

Rodada de acabamento: a identidade continua (tema escuro, laranja, Karla + Syne), mas
cada tela foi revista em espaçamento, hierarquia, estados e movimento. Nada muda no
formato dos dados; o estado de leitura só ganha um campo novo (`daily_items`).

### Visual
- Escalas únicas de raio, sombra e tempo de animação; Syne só em título de tela, destaque
  e marca; números tabulares; topo e leitor no mesmo preto azulado do app.
- **Um conjunto só de ícones**, de traço. Menu lateral e topo redesenhados, com item ativo
  que desliza; os glifos de texto (⧉ ⤢ ‹ ›) viraram ícones.
- Botões em três níveis (principal, secundário, perigo), diálogos e avisos com ícone e
  ação, switch novo, estados vazios com ilustração, **Configurações em duas colunas**.
- Capas com mais respiro e **título em até duas linhas** (o número da edição não é mais
  cortado); opção **Capas menores** por aparelho; título da aba do navegador por tela.

### Biblioteca e telas
- **Menu de contexto em todas as telas**, agrupado, abrindo a partir do ponto do clique;
  no PC as ações mais usadas também aparecem sobre a capa.
- **Remover com "Desfazer"** (lidas, fila, progresso): a tela responde na hora e a
  gravação só acontece se você não desfizer.
- **Modo de seleção** refeito: círculo em cada capa, barra de ações flutuante embaixo,
  botão **Todas/Nenhuma**; sai com Cancelar, `Esc` ou ao navegar.
- **Busca** mais rápida, com resultados agrupados por origem e navegação por teclado.
- Carregamento com esqueleto no formato da grade (só se demorar mais de 150 ms) e erro com
  **Tentar de novo**; botões demorados mostram andamento e resultado.
- **Voltar do leitor** devolve a mesma tela e a mesma rolagem, destacando a HQ lida.
- O balão de páginas da capa some ao abrir o menu, ao clicar e ao rolar.

### Início
- **Atividade de leitura** refeita: filtro de período (30 dias, 3 meses, 12 meses ou um
  ano), números do período, grade que se ajusta à largura **sem rolagem horizontal** e
  troca de período com transição.
- **Painel do dia**: clicar ou tocar num dia mostra as HQs lidas nele, com capa e
  **quantas páginas de cada** (registrado a partir desta versão; dias anteriores mostram o
  total do dia e as concluídas).

### Leitor
- Controles sobre um degradê (sem faixas sólidas), contador único "n de N", setas que
  seguem o sentido de leitura no modo mangá.
- **Miniatura da página** ao arrastar a barra de progresso.
- Resistência elástica no zoom e no arrasto além da borda.
- Aviso de fim de HQ com uma ação principal ("Ler a próxima").
- Dica das zonas de toque na primeira vez em cada aparelho.

### Perfis e servidor
- Tela de perfis mais leve; "Excluir perfil" não compete mais com "Salvar"; tela de
  servidor desligado em português.
- O leitor (`reader.html`) passa a ser servido com `Cache-Control: no-cache`: mudanças
  nele chegam sem precisar forçar a atualização do navegador.
- O servidor grava as páginas lidas **por HQ e por dia** (`daily_items`), além do total
  diário; o campo entra no exportar/importar.

### Acessibilidade e movimento
- Animações só com `transform`/`opacity`, todas desligadas com `prefers-reduced-motion`;
  alvos de toque de 44 px no iPad; todo efeito de hover tem equivalente no toque.

## [1.1.0] — 2026-11-04

### Google Drive
- Enviar a credencial pelo próprio app: a página "Conectar o Google Drive" tem
  **Escolher arquivo** para o JSON baixado do Google Cloud (sem renomear/mover). O app
  confere se é do tipo Desktop, explica o erro se for do tipo Web e já abre o login.
  Aceito só no navegador do PC onde o servidor roda.

## [1.0.0] — 2026-11-04

Primeira versão pública.

### Biblioteca e leitura
- Fontes **Google Drive** (somente leitura, OAuth) e **pastas locais**; formatos CBZ, CBR,
  CB7, PDF, ZIP e RAR, inclusive arquivos do Drive sem extensão (detecção por tipo/bytes).
- Capas automáticas com leitura parcial (CBZ por Range, PDF pelos primeiros 2 MB); capa de
  pasta editável.
- Leitor para PC e toque: zoom, página que acompanha o dedo, modo mangá, página dupla,
  brilho/contraste, tela cheia, barra de progresso arrastável, retomada sincronizada,
  nota ao terminar e atalho para o próximo volume.
- Ordenar, filtrar, agrupar séries, seleção em lote, busca (Drive + local).

### Organização
- **Perfis** estilo Netflix ("Quem está lendo?"), com avatar pronto ou foto.
- Início com "Continuar lendo", prateleiras e mapa de atividade; Andamento, Lidas (por
  mês), Fila, Listas (coleções), notas e "marcar pasta como lida".
- Backup: exportar/importar estado do perfil (JSON).
- Ajuda dentro do app (botão **?** / tecla `?`).

### Plataforma
- PWA instalável (tela de início do iPad/celular); cache LRU de arquivos do Drive.
- Instalação guiada no Windows (`setup.bat`) com atalho na Área de Trabalho
  (`criar-atalho.bat`); `run.sh` para Linux (e macOS, experimental).
- Python 3.11, 3.12 e 3.13; testes automatizados (API + extração) em Windows e Linux via
  GitHub Actions. macOS: experimental (roda pelo `run.sh`, ainda fora do CI).

### Segurança
- API restrita à mesma origem: sem CORS por padrão e chamadas de outras origens recusadas
  com 403 (sites de terceiros não leem pastas/estado nem desligam o servidor).
- Dependências atualizadas (inclui correção de segurança do Pillow, CVE-2024-28219).
