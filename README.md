# Painel Cartório Cumprimento

Painel web da 2ª Vara Especializada de Cumprimento de Sentença do Tribunal de Justiça da Paraíba (TJPB). Reúne consulta de distribuição de processos por subdígito, atalhos de balcão e serviços, estação de minutas com IA e o manual de regras da unidade.

## Acesso publicado

O painel está no GitHub Pages:

https://solucoessustentaveistjpb-alt.github.io/cartorio_cumprimento/

A tela inicial pede autenticação. Depois do acesso, o menu oferece quatro áreas: **Consulta de Processos**, **Balcão & Serviços**, **Estação IA do Cartório** e **Manual & Suporte**.

## Principais funcionalidades

### Consulta de Processos

- **Busca individual:** informe o número CNJ (20 dígitos, com ou sem máscara). O painel calcula o subdígito (dois últimos dígitos do sequencial, de 00 a 99) e mostra o servidor responsável e a equipe.
- **Busca em lote:** cole uma lista ou importe arquivo `.txt`, `.csv`, `.xlsx` ou `.xls`. O resultado aparece em tabela com processo, subdígito, servidor e equipe.
- **Planilha Excel:** exporta o lote processado.
- **Limpar Caixa:** apaga só o texto da entrada; a tabela já processada permanece.
- **Excluir com backup e Limpar:** gera a planilha Excel do lote atual e em seguida limpa a memória da distribuição.

A consulta usa a tabela de subdígitos e equipes gravada no próprio `index.html`. Não há consulta a sistema processual externo.

### Balcão & Serviços

Atalhos para portais usados no dia a dia, entre eles ponto remoto (com relógio na tela), balcão virtual, ouvidoria, suporte de TI, SEI, SAO, painéis de BI, malote digital, DJEN (com a data do dia), DJE, DataJud, BRBjus, área do servidor, legislação, plantões, pautas, ferramentas de IA e Google Workspace. Os links abrem em nova aba.

### Estação IA do Cartório

Modelos rápidos para certidão de decurso de prazo, ato ordinatório, certidão de trânsito em julgado e ofício requisitório. É possível editar a instrução, gerar a minuta e copiar o texto. Se o serviço de IA não responder, o painel indica o uso de Minuta IA ou Gemini na aba de serviços.

### Manual & Suporte

Explica a regra do subdígito e apresenta a tabela oficial de distribuição (00 a 99) por equipe.

### Aparência e acessibilidade

- Alternância entre modo claro e modo escuro.
- Central de acessibilidade: tamanho da fonte, alto contraste, fonte para dislexia, espaçamento, destaque em negrito, régua de leitura e filtros de cor.

## Como usar

1. Abra o endereço publicado no GitHub Pages.
2. Entre com as credenciais institucionais do painel.
3. Em **Consulta de Processos**, pesquise um número ou processe um lote.
4. Use **Balcão & Serviços** para abrir os sistemas.
5. Em **Estação IA**, escolha um modelo ou escreva a instrução e gere a minuta.
6. Consulte **Manual & Suporte** para conferir a regra do subdígito e a tabela de distribuição.
7. Use **Sair** para voltar à tela de autenticação.

## Dados, backup e importação

O painel é estático e roda no navegador. Não há banco de dados no servidor.

- **`localStorage`:** guarda o tema (`tjpb_theme`) e a escala de fonte da acessibilidade (`accessibility_settings`). Essas preferências ficam só neste navegador e neste dispositivo.
- **Lote de processos:** o resultado fica na memória da página (`resultadosLoteMemoria`). Recarregar ou fechar a aba apaga essa lista.
- **Backup do lote:** use **Planilha Excel** ou **Excluir com backup e Limpar**. O arquivo `.xlsx` é baixado no computador.
- **Importação de lote:** arquivos `.txt`, `.csv`, `.xlsx` ou `.xls` preenchem a caixa de entrada. Não há importação de backup em JSON nem uso de IndexedDB.

Para recuperar um lote, importe de novo a lista de processos ou a planilha de origem e processe novamente. A planilha exportada serve como cópia do resultado.

## Estrutura de arquivos

| Arquivo | Função |
| --- | --- |
| `index.html` | Painel completo: interface, estilos e lógica |
| `README.md` | Esta documentação |
| `.nojekyll` | Evita o processamento Jekyll no GitHub Pages |
| `.github/workflows/static.yml` | Publica o conteúdo estático no GitHub Pages |

## Como atualizar

1. Altere os arquivos necessários em uma branch.
2. Abra um Pull Request para a `main`.
3. Depois do merge na `main`, o workflow `Deploy static content to Pages` publica o site.
4. Confira o resultado em https://solucoessustentaveistjpb-alt.github.io/cartorio_cumprimento/

Alterações mescladas na `main` atualizam o GitHub Pages. O workflow também pode ser disparado manualmente na aba Actions do repositório.
