# Mentalista — Manual do Usuário

**Aplicação:** Mentalista — Estúdio de mapas mentais  
**Plataforma:** Progressive Web App (PWA), HTML/CSS/JavaScript sem bibliotecas externas obrigatórias  
**Site:** https://magpe-stack.github.io/Mentalista/  
**Código-fonte:** https://github.com/magpe-stack/Mentalista  

> **Leia primeiro:** os projetos são guardados principalmente no navegador, e o histórico no IndexedDB. Faça backups JSON regularmente. Instalação, acesso direto a arquivos, notificações e compartilhamento dependem de permissões e compatibilidade. A disponibilidade de recursos que dependem do sistema operacional varia conforme o navegador e as permissões concedidas.

## Apresentação

O Mentalista é uma ferramenta de organização visual do conhecimento. Seu espaço de trabalho é um Palco amplo, onde caixas representam ideias e conexões indicam relações. O aplicativo combina mapas mentais, listas, checklists, notas, imagens e textos formatados em projetos locais. É especialmente útil para escritores, estudantes, pesquisadores, profissionais que planejam atividades e qualquer pessoa que precise transformar informações dispersas em uma estrutura compreensível.

O programa foi concebido como PWA: pode ser aberto pelo navegador ou instalado como aplicativo em plataformas compatíveis. O trabalho principal não depende de login ou de um serviço de nuvem. O funcionamento offline depende de os arquivos estáticos terem sido armazenados corretamente. Os projetos podem ser exportados para JSON, e outros formatos oferecem maneiras diferentes de visualizar, compartilhar ou imprimir conteúdos.

Este manual apresenta os conceitos, as funções, os procedimentos operacionais, os cuidados com os dados e a solução de problemas. Não confunda recursos de armazenamento local com sincronização em nuvem, nem notificações locais com Web Push. Ao longo do texto, os exemplos são procedimentos sugeridos; algumas opções podem não aparecer em todos os navegadores.

## Índice

1. [Primeiros passos e conceitos](#primeiros-passos-e-conceitos)
2. [Interface geral e menus](#interface-geral-e-menus)
3. [Projetos: Novo, Projetos, Modelos, Renomear e Excluir](#projetos-novo-projetos-modelos-renomear-e-excluir)
4. [Criação, edição e seleção de nós](#criacao-edicao-e-selecao-de-nos)
5. [Conexões, elos e relações](#conexoes-elos-e-relacoes)
6. [Movimentação, fixação e duplicação](#movimentacao-fixacao-e-duplicacao)
7. [Listas rápidas e checklists](#listas-rapidas-e-checklists)
8. [Editor flutuante e textos formatados](#editor-flutuante-e-textos-formatados)
9. [Lero-lero e extração de informações](#lero-lero-e-extracao-de-informacoes)
10. [Notas externas e anexos de imagem](#notas-externas-e-anexos-de-imagem)
11. [Prioridade, etiquetas e prazos](#prioridade-etiquetas-e-prazos)
12. [Modelos prontos](#modelos-prontos)
13. [Organização automática e ramificações](#organizacao-automatica-e-ramificacoes)
14. [Zoom, ponteiro, mãozinha e minimapa](#zoom-ponteiro-maozinha-e-minimapa)
15. [Busca e substituição](#busca-e-substituicao)
16. [Aparência e configurações](#aparencia-e-configuracoes)
17. [Calculadora flutuante](#calculadora-flutuante)
18. [Arquivo: JSON e operações seguras](#arquivo-json-e-operacoes-seguras)
19. [Importação, Markdown, SVG e impressão](#importacao-markdown-svg-e-impressao)
20. [Compartilhamento nativo](#compartilhamento-nativo)
21. [Abertura pelo explorador e salvamento direto](#abertura-pelo-explorador-e-salvamento-direto)
22. [Área de transferência e imagens PNG](#area-de-transferencia-e-imagens-png)
23. [Histórico e recuperação](#historico-e-recuperacao)
24. [Notificações locais e lembretes](#notificacoes-locais-e-lembretes)
25. [Instalação, atalhos e janelas do sistema](#instalacao-atalhos-e-janelas-do-sistema)
26. [Offline, cache e atualização](#offline-cache-e-atualizacao)
27. [Armazenamento, integridade e backup](#armazenamento-integridade-e-backup)
28. [Manutenção e reparação](#manutencao-e-reparacao)
29. [Acessibilidade e teclado](#acessibilidade-e-teclado)
30. [Problemas frequentes e soluções](#problemas-frequentes-e-solucoes)
31. [Fluxos de trabalho recomendados](#fluxos-de-trabalho-recomendados)
32. [Privacidade, limites e boas práticas](#privacidade-limites-e-boas-praticas)
33. [Ajuda, referência e suporte](#ajuda-referencia-e-suporte)
34. [Compatibilidade de dispositivos e tamanho da janela](#compatibilidade-de-dispositivos-e-tamanho-da-janela)
35. [Conservação dos projetos e responsabilidades do usuário](#conservacao-dos-projetos-e-responsabilidades-do-usuario)

<a id="primeiros-passos-e-conceitos"></a>

## 1. Primeiros passos e conceitos

### O que é e quando utilizar

Um projeto é um mapa independente, armazenado no navegador. Um nó é uma caixa de conteúdo; um elo é a conexão visual entre duas caixas. O Palco é a área onde os nós ficam posicionados. A seleção determina sobre qual caixa os comandos atuam.

### Como utilizar, passo a passo

Abra o Mentalista, escolha Arquivo → Projetos → Novo e dê um nome identificável. Clique em Novo nó ou use Insert para criar a primeira ideia. Dê nomes curtos às caixas, crie filhos para subdivisões e organize o mapa quando ele crescer. Salve uma cópia JSON ao terminar a sessão. O salvamento local é automático, mas não substitui uma cópia externa.

### Cuidados e observações

Evite abrir dois separadores do mesmo navegador para editar simultaneamente o mesmo projeto; alterações concorrentes podem produzir resultados inesperados. Não trate o fechamento do navegador como equivalente a um backup.

<a id="interface-geral-e-menus"></a>

## 2. Interface geral e menus

### O que é e quando utilizar

A barra superior contém Arquivo, Editar, Exibir, Sistema e Ajuda. Os comandos são agrupados por finalidade para não misturar administração de projetos, criação de conteúdo, visualização e manutenção. A barra de ferramentas contém recursos contextuais; alguns só aparecem quando uma caixa está selecionada.

### Como utilizar, passo a passo

Em Arquivo administre projetos e arquivos. Em Editar crie, duplique, conecte ou exclua caixas e abra o Editor. Em Exibir controle zoom, organização, navegação e aparência. Em Sistema configure o aplicativo, consulte notificações e execute manutenção. Em Ajuda abra o manual, a referência de atalhos, o mapa de controles e as informações da registro.

### Cuidados e observações

Se um botão parecer ausente, confira se há uma seleção ativa, se um submenu está recolhido e se o tamanho da tela ocultou ferramentas contextuais. Os menus podem ser fechados clicando fora deles.

<a id="projetos-novo-projetos-modelos-renomear-e-excluir"></a>

## 3. Projetos: Novo, Projetos, Modelos, Renomear e Excluir

### O que é e quando utilizar

Os projetos são independentes: cada um possui seu conjunto de nós, elos e informações. O seletor de projetos mostra os mapas guardados no navegador atual. Modelos criam mapas novos, em vez de modificar um projeto existente.

### Como utilizar, passo a passo

Use Novo para iniciar em branco; Projetos para alternar entre mapas; Modelos para partir de uma estrutura pronta; Renomear para atualizar a identificação; Excluir somente depois de verificar se existe uma cópia JSON recuperável. Escolha nomes descritivos, por exemplo “Livro — personagens” e “Livro — enredo”, para evitar confusão.

### Cuidados e observações

Excluir um projeto é diferente de remover uma caixa. Antes de exclusões importantes, use Guardar ou Backup. Os dados do navegador são específicos do perfil, do domínio e do dispositivo.

<a id="criacao-edicao-e-selecao-de-nos"></a>

## 4. Criação, edição e seleção de nós

### O que é e quando utilizar

Cada nó representa uma ideia, assunto ou atividade. O nó inicial é a origem natural do mapa, mas o aplicativo permite conexões entre caixas existentes. Selecionar um nó habilita comandos de filho, irmão, propriedades, anexos e exclusão.

### Como utilizar, passo a passo

Use Insert para um novo nó, Tab para um filho e Enter para um irmão, desde que o foco esteja no Palco e não em um campo de texto. Dê duplo clique na caixa para editar propriedades quando o contexto permitir. Use Ctrl+clique para selecionar mais de uma caixa e Ctrl+A para selecionar todas. Arraste uma caixa selecionada para reposicioná-la.

O nó simples é uma caixa compacta que exibe apenas o título, sem rodapé de botões. Crie-o pelo botão Simples na barra inferior ou por Editar → Criar → Nó simples. O novo nó abre diretamente para digitação. Dê duplo clique ou use Editar na barra inferior para alterar o título dentro da própria caixa. Enter ou um clique fora confirma; Esc cancela. A caixa acompanha o texto até ser redimensionada manualmente. Selecione o nó e arraste as alças nas bordas ou nos cantos para ajustar largura e altura. O texto quebra automaticamente e uma barra de rolagem discreta aparece quando necessário. As dimensões são salvas com o projeto. A porta de conexão fica oculta durante a edição. Selecione a caixa para revelar a porta de conexão. Use Duplicar, ao lado de Editar na barra inferior, para copiar qualquer tipo de caixa selecionada, sem copiar seus elos. Em Editar → Edição, use Alternar nó simples / convencional para mudar a apresentação sem alterar o conteúdo, a posição ou os elos. Notas e imagens locais podem ser abertas pelos controles de anexos do nó simples. Use Recolher / expandir ramificação para controlar os descendentes. As cores acompanham o tema e podem ser personalizadas.

A Biblioteca Visual possui dois acessos na barra inferior: o rosto sorridente abre Emoticons e o botão com formas geométricas abre Ícones. Cada acervo tem seu próprio seletor de categorias, pesquisa e paginação. São 3.750 emojis Noto e 3.711 ícones ColorTicons em SVG estático. Os ícones são organizados por temas em português e pesquisáveis também pelo nome original em inglês. Escolha uma categoria ou Todas as categorias; o contador informa os resultados e a página atual. Use Anterior e Próxima para navegar em páginas de até 72 imagens. Alterar a pesquisa ou categoria retorna à primeira página. As categorias Letras e Bandeiras pertencem aos emoticons. Os ícones ColorTicons, derivados do Tabler Icons, são distribuídos sob licença MIT, preservada em assets/icons/colorticons/LICENSE. Arquivos com prefixo brand- não integram o acervo. As imagens são locais e armazenadas em cache conforme o uso.

Em Inserir em, escolha Caixa selecionada para acrescentar a imagem ao título de uma caixa previamente selecionada ou Elemento independente para colocá-lo diretamente no Palco, sem caixa. Clique na imagem desejada para inseri-la. Selecione o elemento independente e arraste sua porta de conexão até outro emoji ou caixa. Também é possível conectar uma caixa a um emoji. Os elementos independentes podem ser movidos, duplicados e excluídos como os demais nós. As imagens são estáticas e armazenadas em cache conforme utilizadas.


### Cuidados e observações

A exclusão pode remover conexões associadas. Confira a seleção antes de usar Delete. Para recuperar alterações recentes, use Desfazer; para estados antigos ou após fechar o aplicativo, consulte Histórico de alterações.

<a id="conexoes-elos-e-relacoes"></a>

## 5. Conexões, elos e relações

### O que é e quando utilizar

Os elos tornam explícitas as relações entre conceitos. Podem ligar caixas comuns, listas e outros conteúdos. A aparência das linhas é personalizável nas configurações; o vínculo lógico é preservado no projeto JSON.

### Como utilizar, passo a passo

Para conectar, arraste a porta “+” de uma caixa até outra. Para selecionar um elo, clique na linha. Use o comando de remoção do elo selecionado para desfazer apenas a relação, sem apagar as caixas. Ajuste formato, espessura e cores das conexões nas preferências correspondentes.

### Cuidados e observações

Uma conexão não significa necessariamente uma relação hierárquica. Ao usar organização automática, revise o resultado e reposicione manualmente elementos cuja interpretação dependa de ligações cruzadas.

<a id="movimentacao-fixacao-e-duplicacao"></a>

## 6. Movimentação, fixação e duplicação

### O que é e quando utilizar

O Mentalista permite reposicionar nós livremente e manter determinadas caixas fixas. Duplicar nó cria uma cópia independente; duplicar ramificação replica uma caixa e seus descendentes com as conexões internas pertinentes.

### Como utilizar, passo a passo

Selecione a caixa, arraste-a pelo Palco e observe a mudança de posição. Para evitar deslocamentos involuntários, utilize o comando de fixação quando disponível. Para repetir uma estrutura, escolha Duplicar nó ou Duplicar ramificação. Revise os títulos e metadados copiados para não confundir original e duplicata.

Abra Camadas no menu rápido. Cada elemento possui uma linha própria; arraste pela alça ou use as setas para alterar a ordem visual. O topo representa o primeiro plano. O painel não bloqueia o mapa. Para reunir elementos, selecione-os no mapa e use o botão de novo grupo. A seta junto ao nome recolhe ou expande a pasta; o olho e o cadeado controlam seus elementos em conjunto. O botão de adição na pasta recebe a seleção, e a seta de saída retira elementos ou dissolve a pasta sem apagar o conteúdo. Use Ctrl, Shift ou Command ao clicar nas linhas para selecionar vários elementos. O botão de isolamento mostra somente a seleção ou os integrantes do grupo; use o botão no cabeçalho para encerrar o isolamento. A exportação visual considera os elementos visíveis; o JSON preserva o projeto completo, inclusive os elementos ocultos e os grupos. O bloqueio de um grupo é herdado temporariamente por seus integrantes: ao desbloquear a pasta, os bloqueios individuais continuam como estavam. Para editar uma conexão, seus dois elementos devem estar visíveis e desbloqueados.

Use os controles de visibilidade e bloqueio de cada linha. Clique no nome para selecionar um elemento disponível; clique duas vezes para nomear sua camada. A hierarquia é guardada no projeto e pode ser desfeita.

### Cuidados e observações

Duplicar não cria sincronização entre as cópias. Modificar uma caixa duplicada não atualiza automaticamente a original. Ao duplicar conjuntos grandes, verifique a posição e as conexões antes de continuar.

<a id="listas-rapidas-e-checklists"></a>

## 7. Listas rápidas e checklists

### O que é e quando utilizar

Uma lista é uma caixa com tópicos próprios. Os formatos incluem marcadores, numeração e itens marcáveis. É útil para planejamento, tarefas, roteiros de estudo e decomposição de assuntos.

### Como utilizar, passo a passo

Em Editar → Criar → Nova lista rápida, informe um título, escolha o formato e adicione os tópicos. Use o botão de adição para registrar cada item, edite ou remova entradas e marque tarefas concluídas diretamente na caixa quando o formato permitir. A opção Concluídos limpa itens marcados; use-a com cuidado.

### Cuidados e observações

O editor de listas possui limites de quantidade e tamanho. Para conteúdos longos, distribua tópicos em várias listas ou use o Editor flutuante. O ditado depende do reconhecimento de voz do navegador e pode não funcionar offline.

<a id="editor-flutuante-e-textos-formatados"></a>

## 8. Editor flutuante e textos formatados

### O que é e quando utilizar

O Editor serve para conteúdos mais extensos que o título de um nó. Ele funciona em janela flutuante, pode ser movimentado e maximizado, e oferece formatação como negrito, itálico, fontes, tamanhos e realces.

### Como utilizar, passo a passo

**Criar uma caixa de texto:** abra Editar → Edição → Editor flutuante ou pressione Ctrl+Shift+E. Digite o conteúdo, selecione trechos para aplicar a formatação desejada e clique em **Integrar**. O Mentalista cria uma caixa de texto no Palco.

**Editar uma caixa de texto existente:** clique no ícone de edição da própria caixa (ou use o comando de edição correspondente). O Editor abrirá com o conteúdo daquela caixa. Faça as alterações e clique em **Atualizar** para gravá-las **na mesma caixa**, sem criar outra. A caixa mantém sua identidade, posição e conexões.

**Iniciar outro texto:** utilize o comando **Novo rascunho** no Editor para sair da edição da caixa atual e preparar um conteúdo independente. Para criar uma nova caixa, utilize **Integrar**. Experimente copiar texto formatado e colar em outro editor, observando as limitações de compatibilidade.

### Cuidados e observações

O Editor possui um rascunho local, mas ele não substitui uma cópia de segurança do projeto. Ao editar uma caixa já existente, use **Atualizar**; ao criar outra, use **Novo rascunho** e **Integrar**. Antes de descartar o rascunho, confirme o resultado no Palco e exporte o projeto quando necessário.

<a id="lero-lero-e-extracao-de-informacoes"></a>

## 9. Lero-lero e extração de informações

### O que é e quando utilizar

O Lero-lero auxilia na produção de texto fictício para testar layouts e volumes de escrita. O Editor também pode identificar padrões como endereços web, telefones e e-mails em conteúdos textuais.

### Como utilizar, passo a passo

Use os controles do Lero-lero para gerar quantidades de palavras, frases, títulos ou parágrafos de teste. Na extração, revise os itens identificados antes de copiar: um padrão reconhecido automaticamente não confirma que o dado esteja correto ou ativo.

### Cuidados e observações

Não utilize textos fictícios como fontes de pesquisa ou dados factuais. A extração é uma ajuda de edição, não uma ferramenta de validação de contatos.

<a id="notas-externas-e-anexos-de-imagem"></a>

## 10. Notas externas e anexos de imagem

### O que é e quando utilizar

Notas e imagens são anexos opcionais associados a qualquer nó, inclusive nós simples, emoticons e ícones soltos. A lâmpada à esquerda indica uma nota em formato de post-it; a câmera, abaixo, indica imagem. Os anexos ficam fora da área principal da caixa, conectados visualmente ao nó.

### Como utilizar, passo a passo

Selecione um elemento e use a lâmpada (nota) ou a câmera (imagem local) no menu rápido. Os comandos também estão disponíveis no menu Editar. Escolha uma imagem local compatível ou escreva uma nota; depois abra e recolha o anexo pelo ícone correspondente. O aplicativo ajusta imagens para reduzir o tamanho e procura preservar a proporção original.

### Cuidados e observações

Arquivos muito grandes podem aumentar o tamanho do projeto e de seus backups. Verifique se as imagens aparecem corretamente após reabrir o projeto e após exportar/importar um JSON de teste.

<a id="prioridade-etiquetas-e-prazos"></a>

## 11. Prioridade, etiquetas e prazos

### O que é e quando utilizar

Os metadados enriquecem os nós com informações para planejamento. A prioridade pode ser baixa, média, alta ou urgente; etiquetas identificam categorias; prazos indicam datas relevantes.

### Como utilizar, passo a passo

Selecione a caixa e abra Editar → Edição → Prioridade, etiquetas e prazo. Escolha a prioridade, informe etiquetas concisas e selecione uma data de prazo. Use padrões consistentes, por exemplo “pesquisa”, “revisão” e “publicação”, para facilitar leitura e organização.

### Cuidados e observações

O registro de prazo não equivale a uma tarefa agendada no sistema operacional. O aplicativo não possui entrega garantida de notificações com a janela fechada, e a Badging API não foi implementada.

<a id="modelos-prontos"></a>

## 12. Modelos prontos

### O que é e quando utilizar

Os modelos são pontos de partida e não documentos obrigatórios. Existem estruturas para brainstorming, planejamento de projeto, planejamento de história e estudo ou pesquisa.

### Como utilizar, passo a passo

Abra Arquivo → Projetos → Modelos, selecione o modelo apropriado e confirme a criação. Depois renomeie os nós, adicione ou remova ramos e adapte as relações ao seu objetivo. Para uma narrativa, por exemplo, distribua personagens, conflitos, cenas e revisões em ramos distintos.

### Cuidados e observações

O modelo gera um projeto independente. Se já houver trabalho em outro mapa, abra-o pela biblioteca; não espere que a seleção de um modelo mescle conteúdos automaticamente.

<a id="organizacao-automatica-e-ramificacoes"></a>

## 13. Organização automática e ramificações

### O que é e quando utilizar

O Mentalista oferece organização em árvore horizontal, hierarquia vertical e arranjo radial. O recolhimento de ramificações permite esconder temporariamente descendentes sem apagar conteúdo.

### Como utilizar, passo a passo

Abra Exibir → Organizar mapa e escolha a disposição. Experimente cada arranjo em um projeto de teste e use Desfazer se o resultado não atender às suas necessidades. Para concentrar a atenção em uma área, recolha um ramo pelo indicador discreto de expansão e abra-o novamente quando necessário.

### Cuidados e observações

A organização automática é uma proposta geométrica. Mapas com muitas conexões cruzadas podem exigir ajustes manuais. Recolher não significa excluir: os nós continuam armazenados no projeto.

<a id="zoom-ponteiro-maozinha-e-minimapa"></a>

## 14. Zoom, ponteiro, mãozinha e minimapa

### O que é e quando utilizar

O Ponteiro seleciona e manipula caixas; a Mãozinha move a área de visualização. Zoom altera apenas a escala do Palco. O minimapa mostra a distribuição geral das caixas e facilita a navegação em mapas extensos.

### Como utilizar, passo a passo

Em Exibir → Navegação, ative o minimapa, ajuste à tela ou centralize a origem. Use os botões + e − de zoom, a roda do mouse quando aplicável, V para Ponteiro e H para Mãozinha. O espaço alterna as ferramentas fora de campos de texto; a barra superior também oferece botões rápidos.

### Cuidados e observações

Se o mapa parecer vazio, primeiro use Ajustar à tela ou Centralizar origem. É possível que a câmera esteja deslocada ou com zoom muito distante. Tela cheia é diferente de maximizar a janela instalada.

<a id="busca-e-substituicao"></a>

## 15. Busca e substituição

### O que é e quando utilizar

A busca ajuda a localizar nós pelo título, descrição e conteúdo de listas. A substituição modifica ocorrências textuais conforme as regras do comando e pode afetar várias caixas.

### Como utilizar, passo a passo

Pressione Ctrl+F ou Exibir → Navegação → Buscar nós, digite o termo e percorra os resultados com as setas e Enter. Antes de substituir, confira a quantidade de ocorrências e o texto exato. Execute a alteração somente após revisar o alcance.

### Cuidados e observações

A busca pode ignorar acentos e maiúsculas; a substituição não necessariamente segue as mesmas regras. Textos HTML formatados não são substituídos automaticamente como se fossem texto simples.

<a id="aparencia-e-configuracoes"></a>

## 16. Aparência e configurações

### O que é e quando utilizar

O Mentalista oferece temas claro e escuro, personalização de cores e tipografia, configurações de grade, encaixe, conexões e animações. As preferências são armazenadas localmente.

### Como utilizar, passo a passo

Use Exibir → Aparência para alternar temas e acessar a personalização. Em Sistema → Preferências → Configurações, ajuste recursos do Palco e da interface. Experimente primeiro em um projeto pequeno; confira contraste, legibilidade e tamanho dos controles após mudanças visuais.

### Cuidados e observações

Restaurar configurações padrão altera preferências, não deveria remover projetos. Ainda assim, faça backup antes de qualquer operação de manutenção importante e verifique as confirmações exibidas.

<a id="calculadora-flutuante"></a>

## 17. Calculadora flutuante

### O que é e quando utilizar

A calculadora é uma ferramenta auxiliar para cálculos rápidos durante a elaboração do mapa. Ela não precisa substituir a área de trabalho e pode ser aberta enquanto o projeto permanece visível.

### Como utilizar, passo a passo

Abra pelo ícone da calculadora no cabeçalho. Execute as operações disponíveis, copie o resultado e cole-o no Editor, em uma nota ou em uma caixa. Feche a calculadora quando precisar de mais espaço no Palco.

### Cuidados e observações

Resultados numéricos dependem da expressão digitada e das regras de precisão do JavaScript. Para cálculos financeiros ou científicos críticos, confira os resultados com uma ferramenta apropriada.

<a id="arquivo-json-e-operacoes-seguras"></a>

## 18. Arquivo: JSON e operações seguras

### O que é e quando utilizar

JSON é o formato indicado para preservar a estrutura editável de um projeto. O menu Arquivo → JSON contém Guardar, Atualizar, Abrir, Salvar como, Backup, Restaurar e Histórico. Esses comandos têm consequências diferentes.

### Como utilizar, passo a passo

Guardar baixa uma cópia do projeto. Atualizar grava no arquivo previamente autorizado para o projeto atual quando o navegador permite. Abrir importa um projeto individual como novo. Salvar como escolhe um novo destino. Backup gera cópia de todos os projetos; Restaurar recupera um backup geral mediante confirmação. Histórico abre as estados anteriores.

### Cuidados e observações

Nunca confunda Guardar com Atualizar: download de uma nova cópia não sobrescreve necessariamente o arquivo antigo. Antes de Restaurar, guarde um backup atual. O navegador pode não suportar gravação direta em arquivos externos.

<a id="importacao-markdown-svg-e-impressao"></a>

## 19. Importação, Markdown, SVG e impressão

### O que é e quando utilizar

Além de JSON, o Mentalista importa e exporta Markdown e exporta o mapa em SVG. A impressão prepara uma representação visual para papel ou PDF pelo diálogo do navegador.

### Como utilizar, passo a passo

Em Arquivo → Outros formatos → Markdown, escolha Importar ou Exportar. Use SVG para obter uma imagem vetorial do mapa e Imprimir para gerar uma saída impressa. Confira o enquadramento e a escala antes de confirmar a impressão; mapas muito largos podem exigir orientação paisagem.

### Cuidados e observações

Markdown descreve hierarquia textual e não é equivalente a um backup completo. Imagens, conexões livres e detalhes visuais podem não sobreviver a essa conregistro. Para restauração integral, prefira JSON.

<a id="compartilhamento-nativo"></a>

## 20. Compartilhamento nativo

### O que é e quando utilizar

A Web Share API permite encaminhar arquivos e textos ao painel nativo do dispositivo quando suportada. A interface oferece opções de JSON, Markdown, SVG, texto e link público do aplicativo.

### Como utilizar, passo a passo

Abra Arquivo → Outros formatos → Compartilhar, escolha o tipo de conteúdo e selecione o aplicativo de destino no painel do sistema. Se o compartilhamento não estiver disponível, utilize a alternativa de download ou cópia oferecida pela interface.

### Cuidados e observações

Compartilhar o link público do Mentalista não publica o mapa que está no seu navegador. Ao compartilhar um JSON, revise se ele contém notas ou imagens privadas antes de enviá-lo.

<a id="abertura-pelo-explorador-e-salvamento-direto"></a>

## 21. Abertura pelo explorador e salvamento direto

### O que é e quando utilizar

Em plataformas compatíveis, o manifesto associa extensões JSON e Markdown ao PWA instalado. A File Handling API pode entregar arquivos ao aplicativo; a File System Access API permite abrir e gravar arquivos autorizados pelo usuário.

### Como utilizar, passo a passo

Instale o Mentalista e procure a opção Abrir com no explorador do sistema. Confirme a importação quando solicitada. Para gravar diretamente, utilize Atualizar ou Salvar como, conforme a situação. Em navegadores incompatíveis, mantenha o fluxo convencional de importação e download.

### Cuidados e observações

O comportamento varia entre Windows, Android, Chrome e Edge. A associação não garante abertura por duplo clique em todos os ambientes. O aplicativo não deve substituir um arquivo externo sem o consentimento apropriado.

<a id="area-de-transferencia-e-imagens-png"></a>

## 22. Área de transferência e imagens PNG

### O que é e quando utilizar

A área de transferência permite copiar texto, conteúdo formatado e conjuntos de caixas. O módulo avançado também tenta copiar e colar imagens PNG anexadas, conforme as permissões do navegador.

### Como utilizar, passo a passo

Em Editar → Área de transferência, selecione as caixas e use Copiar caixas; depois escolha Colar caixas para criar novas caixas com identificadores próprios. Para imagens, selecione a caixa correta e use Copiar imagem ou Colar imagem. Em outros aplicativos, o conteúdo estruturado pode ser reduzido a texto.

### Cuidados e observações

A cópia estruturada é específica da sessão atual. Permissões de leitura e gravação na área de transferência dependem de gesto do usuário, contexto seguro e suporte do navegador. Confira o destino antes de colar.

<a id="historico-e-recuperacao"></a>

## 23. Histórico e recuperação

### O que é e quando utilizar

O histórico usa IndexedDB e é separado do armazenamento principal de projetos. Há capturas manuais e automáticas; o limite previsto é de 25 registros por projeto, com até 15 automáticas. O mecanismo automático considera períodos de inatividade e espaçamento entre registros.

### Como utilizar, passo a passo

Abra Arquivo → JSON → Histórico, crie uma registro nomeada antes de uma grande reorganização e consulte as datas e contagens de nós. Para voltar a um estado anterior, escolha Restaurar e confirme. O sistema procura guardar uma registro de proteção do estado atual antes de substituir o mapa.

### Cuidados e observações

O histórico é local e pode desaparecer se os dados do site forem limpos. Não confunda histórico com backup externo. Uma registro antiga também pode conter erros ou anexos ausentes; confira o resultado após restaurar.

<a id="notificacoes-locais-e-lembretes"></a>

## 24. Notificações locais e lembretes

### O que é e quando utilizar

A Central de notificações permite cadastrar lembretes com texto, data e hora, testar a permissão e ativar alertas de backup. Não existe servidor de Web Push no Mentalista.

### Como utilizar, passo a passo

Abra Sistema → Notificações → Central de notificações, solicite permissão se desejar avisos do sistema e crie um lembrete de teste para um horário próximo. Ative ou desative alertas conforme sua preferência. Se o navegador não permitir notificações nativas, confira o aviso dentro do aplicativo.

### Cuidados e observações

Os lembretes são verificados enquanto o aplicativo está aberto ou quando você retorna a ele. Não há garantia de disparo com o PWA completamente fechado. Não utilize esses lembretes como único mecanismo para compromissos críticos.

<a id="instalacao-atalhos-e-janelas-do-sistema"></a>

## 25. Instalação, atalhos e janelas do sistema

### O que é e quando utilizar

O Mentalista possui manifesto PWA, ícones próprios, service worker e convite de instalação personalizado em ambientes compatíveis. Os App Shortcuts incluem Novo Projeto, Meus Projetos e Buscar Nós. Em desktop compatível, o Window Controls Overlay aproveita a região superior da janela instalada.

### Como utilizar, passo a passo

Abra Sistema → Manutenção → Instalar ou utilize o menu do navegador. Depois de instalado, procure os atalhos no menu de contexto do ícone. Em desktop, experimente maximizar e restaurar a janela para verificar o cabeçalho adaptativo.

### Cuidados e observações

A instalação e a disponibilidade de atalhos variam conforme o navegador. A desinstalação deve ser realizada pelo sistema operacional ou navegador; o botão do aplicativo apresenta instruções, não remove a instalação diretamente.

<a id="offline-cache-e-atualizacao"></a>

## 26. Offline, cache e atualização

### O que é e quando utilizar

O service worker armazena recursos essenciais como HTML, CSS, JavaScript, manifesto e ícones. O aplicativo pode abrir offline após a instalação adequada dos recursos. Projetos e histórico são guardados separadamente do cache estático.

### Como utilizar, passo a passo

Abra o Mentalista conectado, aguarde o carregamento e consulte Sistema → Manutenção → Verificar disponibilidade offline. Desative a conexão e teste a abertura em uma nova sessão. Quando houver atualização, use Verificar atualizações e recarregue conforme orientação. Reparar aplicativo tenta recuperar arquivos essenciais.

### Cuidados e observações

Estar offline não impede editar projetos locais, mas APIs como compartilhamento, ditado e acesso externo podem exigir suporte adicional. Uma atualização de cache não é um backup dos projetos. Evite limpar dados do site.

<a id="armazenamento-integridade-e-backup"></a>

## 27. Armazenamento, integridade e backup

### O que é e quando utilizar

A manutenção consulta espaço usado, solicita persistência de armazenamento quando suportada e verifica estruturas de projetos e backups JSON. Essas verificações são predominantemente de leitura e não representam auditoria criptográfica completa.

### Como utilizar, passo a passo

Em Sistema → Manutenção, consulte Armazenamento, Proteção do armazenamento, Solicitar persistência, Verificar projetos e Verificar backup JSON. Para verificar um backup, selecione o arquivo sem importá-lo e leia o diagnóstico. Guarde cópias em mais de um local físico ou serviço de confiança.

### Cuidados e observações

Persistência não impede exclusão voluntária de dados nem perda do aparelho. Verificação estrutural não garante que todos os textos e imagens estejam semanticamente corretos. Faça testes periódicos de importação em um ambiente seguro.

<a id="manutencao-e-reparacao"></a>

## 28. Manutenção e reparação

### O que é e quando utilizar

A central inclui Instalar, Desinstalar, Verificar atualizações, Diagnóstico, Armazenamento, Limpar cache, Reparar aplicativo, Restaurar configurações e ferramentas de resiliência e persistência.

### Como utilizar, passo a passo

Execute Diagnóstico quando houver comportamento inesperado. Use Reparar aplicativo quando faltarem recursos estáticos e houver conexão disponível. Limpar cache exige confirmação e não deveria excluir projetos. Restaure configurações somente quando quiser recuperar preferências padrão.

### Cuidados e observações

Não utilize limpeza dos dados do site como primeira medida de solução de problemas. Esse procedimento pode apagar localStorage e IndexedDB, incluindo projetos e histórico. Faça backup antes de intervenções no navegador.

<a id="acessibilidade-e-teclado"></a>

## 29. Acessibilidade e teclado

### O que é e quando utilizar

O aplicativo inclui controles identificados, suporte parcial a navegação por teclado, atalhos e opções de redução de animações. Os comandos de edição do Palco são suspensos durante digitação para evitar alterações acidentais.

### Como utilizar, passo a passo

Consulte Ajuda → Referência de controles → Atalhos. Use Ctrl+F para buscar, Ctrl+Z para desfazer, Ctrl+Y para refazer, Ctrl+Shift+L para lista, Ctrl+Shift+E para Editor, V para Ponteiro e H para Mãozinha. Use Escape para sair de buscas ou limpar seleções conforme o contexto.

### Cuidados e observações

Atalhos podem variar em teclados e sistemas operacionais. O foco em um campo de texto pode impedir a execução de atalhos do Palco. Ajuste o contraste e reduza animações se necessário.

<a id="problemas-frequentes-e-solucoes"></a>

## 30. Problemas frequentes e soluções

### O que é e quando utilizar

Falhas aparentes podem ter causas diferentes: câmera deslocada, cache incompleto, permissão negada, arquivo incompatível ou dados indisponíveis no perfil atual. Diagnosticar antes de excluir dados reduz o risco de perda.

### Como utilizar, passo a passo

Se o mapa sumir, use Ajustar à tela. Se um comando não responder, feche diálogos, confirme a seleção e recarregue. Se o aplicativo não abrir offline, verifique a disponibilidade dos arquivos. Se não conseguir salvar diretamente, use Guardar para baixar JSON. Se a importação falhar, confirme o formato e o tamanho do arquivo.

### Cuidados e observações

Se o navegador solicitar limpar dados, interrompa a operação e faça backup. Em caso de comportamento persistente, registre registro, navegador, sistema operacional, passos para reproduzir e mensagens exibidas; essas informações ajudam a corrigir bugs.

<a id="fluxos-de-trabalho-recomendados"></a>

## 31. Fluxos de trabalho recomendados

### O que é e quando utilizar

O Mentalista pode ser usado para pesquisa, planejamento de histórias, estudo, brainstorming e organização de projetos. A qualidade do mapa depende mais da clareza da estrutura que da quantidade de nós.

### Como utilizar, passo a passo

Para estudar: crie um mapa de estudo, separe conceitos em ramos, adicione notas e listas e use busca na revisão. Para escrever: parta do modelo de história, organize personagens e conflitos, integre textos do Editor e exporte Markdown para uma visão linear. Para planejar: utilize prioridades, prazos, checklists e registros manuais antes de mudanças extensas.

### Cuidados e observações

Evite concentrar toda a documentação em um único mapa gigantesco. Divida assuntos em projetos independentes, faça backups gerais e exporte cópias individuais dos projetos mais importantes.

<a id="privacidade-limites-e-boas-praticas"></a>

## 32. Privacidade, limites e boas práticas

### O que é e quando utilizar

O Mentalista não exige conta nem servidor para o trabalho local. Os projetos permanecem no armazenamento da origem web, salvo quando você decide exportar ou compartilhar um arquivo. O software não implementa sincronização automática entre dispositivos.

### Como utilizar, passo a passo

Mantenha um backup geral após alterações significativas, uma cópia individual de projetos críticos e uma registro manual antes de reorganizações grandes. Verifique os arquivos exportados, preserve seus nomes e datas e não dependa apenas do histórico interno.

### Cuidados e observações

Não há Background Sync, Periodic Background Sync, Web Push com servidor ou Badging API. A ausência desses recursos é uma decisão de escopo atual, não um defeito do armazenamento local. Não espere sincronização automática ao trocar de aparelho.

<a id="ajuda-referencia-e-suporte"></a>

## 33. Ajuda, referência e suporte

### O que é e quando utilizar

Ajuda reúne o Manual, Sobre, GitHub, Atalhos e Mapa de Ícones e botões. O Manual completo é um arquivo Markdown no repositório e uma página HTML navegável incluída no pacote para leitura offline.

### Como utilizar, passo a passo

Use o índice no início deste manual para saltar ao assunto desejado. O mapa de controles do próprio aplicativo permite pesquisar o nome de um botão; o quadro de atalhos resume ações de teclado. Para reportar problemas, consulte o repositório oficial e descreva o comportamento observado.

### Cuidados e observações

As telas e recursos dependentes de APIs do sistema precisam ser testados no navegador utilizado. Recursos vinculados a permissões do sistema ou a APIs opcionais podem não estar disponíveis em todos os navegadores.

<a id="compatibilidade-de-dispositivos-e-tamanho-da-janela"></a>

## 34. Compatibilidade de dispositivos e tamanho da janela

### Finalidade

O Mentalista foi concebido para edição visual em uma área de trabalho ampla. Em computadores com Windows, macOS ou Linux, a interface permanece disponível mesmo quando a janela do navegador é reduzida. A organização dos controles pode ficar menos confortável em janelas muito pequenas, mas o aplicativo não substitui a interface por um aviso apenas por causa dessas dimensões.

### Comportamento em dispositivos móveis

Em plataformas móveis identificadas pelo navegador, a tela de compatibilidade pode aparecer quando a área útil da página tiver **menos de 625 pixels CSS de largura ou menos de 500 pixels CSS de altura**. A mensagem informa as dimensões mínimas recomendadas. Ao atingir ambas as dimensões, a interface completa fica disponível.

A identificação da plataforma depende das informações fornecidas pelo navegador; alguns tablets podem se apresentar como computadores. O Mentalista não utiliza a presença de tela sensível ao toque como critério único para essa decisão.

### Como proceder

Se a mensagem aparecer em um celular, utilize um computador ou uma tela que ofereça a área necessária. No desktop, maximize ou redimensione a janela conforme sua preferência. Se precisar conferir a área útil, lembre-se de que as medidas da janela externa não são necessariamente iguais aos pixels CSS disponíveis para a página.

<a id="conservacao-dos-projetos-e-responsabilidades-do-usuario"></a>

## 35. Conservação dos projetos e responsabilidades do usuário

### Onde os dados ficam armazenados

Os projetos são mantidos **localmente no navegador utilizado**, vinculados ao dispositivo, ao perfil do navegador e à origem do aplicativo. Isso **não significa** que os projetos estejam disponíveis automaticamente em outro computador, celular ou navegador. Não há sincronização em nuvem implícita.

### Rotina recomendada de proteção

1. Ao iniciar um trabalho importante, crie um projeto com nome identificável.
2. Durante a edição, confirme periodicamente se as alterações aparecem no mapa.
3. Ao terminar uma sessão, utilize **Guardar** para obter um arquivo JSON do projeto.
4. Periodicamente, utilize **Backup** para conservar uma cópia geral dos projetos.
5. Guarde os arquivos exportados em local de sua escolha, preferencialmente com uma cópia adicional.
6. Antes de limpar dados do navegador, trocar de equipamento ou restaurar um backup, verifique se os arquivos exportados estão acessíveis e íntegros.

O salvamento local automático facilita a continuidade do trabalho, mas **não substitui backups externos**.

## Apêndice A — Tabela de atalhos

| Ação | Atalho ou gesto |
|---|---|
| Novo nó | Insert |
| Nó filho | Tab |
| Nó irmão | Enter |
| Excluir seleção | Delete ou Backspace |
| Desfazer | Ctrl+Z |
| Refazer | Ctrl+Y ou Ctrl+Shift+Z |
| Buscar nós | Ctrl+F |
| Selecionar todas as caixas | Ctrl+A |
| Seleção múltipla | Ctrl+clique |
| Lista rápida | Ctrl+Shift+L |
| Editor flutuante | Ctrl+Shift+E |
| Ponteiro | V |
| Mãozinha | H |
| Alternar ferramenta | Espaço, fora de campos de edição |
| Zoom | Roda do mouse ou botões +/− |
| Conectar caixas | Arrastar o + de uma caixa até outra |
| Editar propriedades | Duplo clique na caixa |
| Fechar busca ou limpar seleção | Escape, conforme contexto |

## Apêndice B — Glossário

**Palco:** área visual onde o mapa é desenhado. **Nó:** caixa que representa uma ideia ou conteúdo. **Elo:** ligação entre nós. **Ramificação:** conjunto de descendentes relacionados. **Projeto:** mapa independente salvo no navegador. **Backup geral:** arquivo JSON contendo vários projetos. **Registro histórico:** estado anterior de um projeto mantido localmente. **Service worker:** processo web que gerencia recursos em cache. **Cache API:** armazenamento de arquivos estáticos do aplicativo. **IndexedDB:** banco local usado pelo histórico. **localStorage:** armazenamento local dos projetos e de preferências. **PWA:** aplicativo web instalável. **Markdown:** formato textual estruturado. **SVG:** formato de imagem vetorial. **Web Share API:** compartilhamento com o sistema operacional. **File System Access API:** acesso autorizado a arquivos locais. **File Handling API:** associação de tipos de arquivo ao aplicativo instalado.

## Apêndice C — Referência dos menus

Os comandos são organizados pelos menus da interface. Um mesmo comando pode aparecer em mais de um local; algumas ações exigem um projeto aberto ou uma caixa selecionada.

### Menu Arquivo

**Projetos:** Novo, Projetos, Modelos, Renomear, Excluir.

**JSON:** Guardar, Atualizar, Abrir, Salvar como, Backup, Restaurar, Histórico, Importar JSON (interno).

**Outros formatos:** Importar, Exportar, SVG, Compartilhar, Imprimir.

**Markdown:** Importar, Exportar.

### Menu Editar

**Criar:** Novo nó, Nova lista rápida, Nó filho, Nó irmão.

**Conexões:** Conectar/desconectar nós, Desfazer elo selecionado.

**Área de transferência:** Copiar caixas, Colar caixas, Copiar imagem, Colar imagem.

**Edição:** Editor flutuante, Duplicar nó, Duplicar ramificação, Prioridade, etiquetas e prazo, Imagem local na caixa, Nota recolhível, Excluir seleção, Desfazer, Refazer.

### Menu Exibir

**Visualização:** Aumentar zoom, Diminuir zoom, Tela cheia.

**Organizar mapa:** Em árvore (horizontal), Hierárquico (vertical), Radial.

**Navegação:** Buscar nós, Mostrar/ocultar minimapa, Ajustar à tela, Centralizar origem.

**Aparência:** Alternar claro/escuro, Modo claro, Modo escuro, Personalizar aparência….

**Ferramentas de navegação:** Ponteiro, Mãozinha.

### Menu Sistema

**Preferências:** Configurações….

**Notificações:** Central de notificações….

**Manutenção:** Abrir Manutenção….

### Menu Ajuda

**Documentação:** GitHub, Manual, Sobre.

**Referência de controles:** Atalhos, Mapa de Ícones e botões.





## Arquivos JSON — Salvar e Abrir

Em **Arquivo → JSON**, **Salvar** grava todos os projetos em um único arquivo JSON. Na primeira gravação em navegadores compatíveis, escolha a pasta e o nome do arquivo. Nas próximas gravações da mesma sessão, o arquivo autorizado será atualizado. Para escolher outro arquivo, reinicie o aplicativo e utilize Salvar novamente.

**Abrir** seleciona um backup geral JSON e, após validação e confirmação, substitui os projetos locais pelo conteúdo do arquivo. Antes de abrir um arquivo, salve os projetos atuais caso deseje preservá-los.

O acesso direto ao sistema de arquivos depende do navegador e do contexto seguro (HTTPS). Onde a API não estiver disponível, Salvar utiliza download como alternativa, sem promessa de sobrescrita automática.
