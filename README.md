# Gerar Encomenda — COOPSINTRA

Módulo interno de Central/Compras para consolidar os mapas submetidos pelas lojas e preparar encomendas por fornecedor. Está integrado no ecossistema Portal Coop.

- **Aplicação:** https://ewertonrezende-star.github.io/gerar-encomenda/?origem=central
- **Repositório:** https://github.com/ewertonrezende-star/gerar-encomenda
- **Branch:** `main`
- **Acesso:** reservado à Central/Compras, de acordo com as permissões configuradas.

## Objetivo

Reunir os dados dos mapas das lojas, organizar as quantidades por fornecedor e gerar uma encomenda consolidada, pronta para revisão, impressão, PDF ou envio por email.

## Funcionalidades

- Consulta dos mapas e dos dados submetidos pelas lojas.
- Separação entre **Encomenda Geral** e **Encomenda Cereais e Rações**.
- Seleção de fornecedor e atualização da encomenda.
- Consolidação de quantidades por artigo e por loja.
- Edição e adição de artigos, de acordo com as opções disponíveis.
- Gravação de encomendas para consulta posterior.
- Visualização da encomenda por fornecedor.
- Geração de PDF e impressão.
- Envio da encomenda por email.
- Mapa interno de distribuição/transferência de excessos entre lojas.
- Sugestões de transferência e cálculo do residual a comprar, quando aplicável.
- Gestão/cadastro de fornecedores.

## Fluxo de trabalho

1. Entrar através do Portal Coop com perfil autorizado da Central/Compras.
2. Selecionar o tipo de encomenda.
3. Escolher o fornecedor.
4. Atualizar os dados agregados dos mapas das lojas.
5. Rever artigos e quantidades.
6. Gravar a encomenda.
7. Gerar PDF, imprimir ou enviar por email.

## Tecnologia e dados

- Aplicação estática em HTML, CSS e JavaScript.
- Supabase para consultar e guardar dados das encomendas e configurações associadas.
- `html2pdf.js` para geração de PDF.
- Publicação no GitHub Pages.

O ficheiro principal é `index.html`; a interface e a lógica da aplicação encontram-se concentradas nesse ficheiro.

## Publicação e desenvolvimento

Para testar localmente, servir a pasta por HTTP:

```bash
python3 -m http.server 8080
```

A publicação atual é servida pelo GitHub Pages a partir da branch `main`.

## Segurança e cuidados operacionais

- Não disponibilizar o módulo como ferramenta pública de encomendas.
- Não colocar passwords, tokens ou chaves privadas no código.
- Manter as permissões e políticas da base de dados alinhadas com o acesso exclusivo da Central/Compras.
- Confirmar fornecedor, artigos, quantidades e lojas antes de enviar uma encomenda.
- Ao alterar cálculos ou regras de distribuição, validar que o stock da Central e as quantidades das lojas continuam a ser tratados separadamente.
- Testar PDF e impressão em várias páginas, incluindo repetição de cabeçalhos e grelha das tabelas.
