# Painel Cartório Cumprimento

Painel interno da 2ª Vara Especializada de Cumprimento de Sentença do Tribunal de Justiça da Paraíba (TJPB). Reúne consulta de distribuição de processos por subdígito, atalhos de balcão e serviços, estação de minutas com IA e o manual de regras da unidade.

## Acesso publicado

https://solucoessustentaveistjpb-alt.github.io/cartorio_cumprimento/

A tela inicial pede autenticação institucional. Depois do acesso, o menu oferece **Consulta de Processos**, **Balcão & Serviços**, **Estação IA do Cartório** e **Manual & Suporte**.

## Como usar

1. Abra o endereço publicado no GitHub Pages, no computador, tablet ou celular (Chrome ou Safari).
2. Entre com as credenciais institucionais do painel.
3. Em **Consulta de Processos**, pesquise um número CNJ ou processe um lote (lista colada ou arquivo `.txt`, `.csv`, `.xlsx`, `.xls`).
4. Use **Balcão & Serviços** para abrir os sistemas do dia a dia.
5. Em **Estação IA**, escolha um modelo ou escreva a instrução e gere a minuta.
6. Consulte **Manual & Suporte** para a regra do subdígito, a tabela de distribuição e o backup das preferências.
7. Use **Sair** para voltar à tela de autenticação.

O painel também pode ser instalado como aplicativo (PWA). Depois da primeira visita com internet, o app shell fica em cache e a consulta, o manual e a interface continuam disponíveis offline. Atalhos externos e a geração de minuta por IA precisam de conexão.

## Onde os dados ficam salvos

O painel é estático e roda no navegador. Não há banco de dados no servidor.

- **Somente neste navegador e neste dispositivo:** tema (`tjpb_theme`) e escala de fonte da acessibilidade (`accessibility_settings`), gravados em `localStorage`.
- **Lote de processos:** o resultado fica na memória da página. Recarregar ou fechar a aba apaga essa lista. Use **Planilha Excel** ou **Excluir com backup e Limpar** para guardar o lote em `.xlsx`.
- **Backup JSON:** em **Manual & Suporte**, exporte ou importe as preferências salvas. No celular, o botão de exportar tenta o compartilhamento do sistema e, se não houver, baixa o arquivo.
- Não há IndexedDB. Limpar os dados do navegador apaga as preferências locais.

## Como atualizar

1. Altere os arquivos necessários em uma branch.
2. Abra um Pull Request para a `main`.
3. Depois do merge na `main`, o workflow `Deploy static content to Pages` publica o site.
4. Confira o resultado em https://solucoessustentaveistjpb-alt.github.io/cartorio_cumprimento/

Se o aplicativo instalado ainda mostrar a versão anterior, feche e abra de novo ou atualize a página para o Service Worker buscar o cache novo.
