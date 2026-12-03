# TOPOLON — Atlas Territorial

Versão estática do site institucional, construída a partir do HTML fornecido. O layout, o terreno 3D, os perfis de elevação e as camadas cartográficas existentes foram preservados.

## Executar localmente

1. Instale o Python, se ainda não estiver disponível.
2. Abra um terminal nesta pasta e execute: python -m http.server 4173
3. Acesse http://localhost:4173/topolon_atlas_territorial_site_institucional.html

Não há package.json nem etapa npm: o projeto de origem é um HTML único com React, Babel, Tailwind e fontes carregados por CDN. A conexão com a internet é necessária para esses recursos externos. As fotografias estão locais em images/.

## Publicar no Vercel

Importe este repositório no Vercel usando a branch `main` e mantenha o framework como `Other`, sem comando de build. O `vercel.json` direciona a rota inicial para o HTML do site. As imagens são servidas da pasta `images/`; recursos externos como React, Babel, Tailwind e fontes precisam de conexão com a internet.

## WhatsApp

A configuração fica no início do script incorporado no HTML, no objeto siteConfig. O número está como whatsappNumber e whatsappIsTemporary está definido como true. Para trocar pelo número oficial, altere somente esse objeto e atualize o indicador temporário.

O botão abre uma conversa com uma mensagem preenchida. O formulário também prepara uma mensagem com os dados digitados. Nada é enviado automaticamente; a pessoa revisa e confirma no WhatsApp.

## Conteúdo e fotografias

- As 10 fotografias locais são referências editoriais externas.
- Os créditos, links de origem e licença estão em CREDITS.md e na seção de créditos no rodapé.
- As imagens não representam projetos executados pela TOPOLON.
- O portfólio permanece vazio até existirem trabalhos autorizados para publicação.
- A seção de credenciais preserva apenas as informações verificáveis já presentes no arquivo original.

## Limite funcional

O formulário valida os campos no navegador e abre o WhatsApp com a mensagem preenchida. Não há envio para servidor nem armazenamento dos dados.