
# Ferramentaria Inteligente — MVP (GitHub Pages)

MVP 100% front-end para controle de ferramentas com **login/cadastro**, **scanner de QR Code**, **empréstimo/devolução**, **impressão de etiquetas**, e **configuração de marca**. Persistência em `localStorage` — ideal para um protótipo rápido no GitHub Pages.

## Publicação
1. Crie um repositório e envie `index.html` na raiz.
2. Em **Settings → Pages**, selecione **Deploy from a branch** e aponte para a branch (ex.: `main`) e diretório `/`.
3. Acesse a URL informada pelo GitHub Pages.

> Dica: câmera só funciona sob **HTTPS** (GitHub Pages já fornece HTTPS).

## Login / Admin
- Admin inicial: `rafael.souza10@vale.com` · Senha: `Vale@2025`
- Você pode cadastrar novos usuários em **Usuários (somente admin)**.

## Recursos
- Ferramentas: criar/editar, emprestar/devolver, filtro por status.
- Scanner: `html5-qrcode` para ler QR pelo navegador.
- Etiquetas: geração e impressão de QR Codes (`qrcodejs`).
- Exportar/Importar JSON para backup do `localStorage`.
- Marca: logo/título/tagline/cores e webhook de e-mail (Power Automate).

## Integração (opcional)
Preencha o **Webhook de e-mail** com a URL de um `HTTP Request` do Power Automate. Eventos enviados:
```json
{ "kind": "emprestimo|devolucao", "tool": {…}, "user": {…}, "at": "ISO" }
```

## Avisos
- É um MVP sem backend: não usar para dados sensíveis.
- Para produção: SSO (Entra ID), API/Dataverse/SharePoint e regras no servidor.
