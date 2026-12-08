# UAI Ferragista — Página de links: pendências

## Arquivos a receber
- [ ] **Logomarca original** → salvar como `assets/logo-uai-ferragista.png` (PNG com fundo transparente, ≥ 512 px). Até lá o cabeçalho exibe "UAI" em texto. Também é usada no `og:image`.
- [ ] **Símbolo da marca (engrenagem)** → regenerar favicon e `assets/apple-touch-icon.png` (180×180) a partir dele. Hoje é uma engrenagem amarela genérica nas cores da marca.

## Dados a validar
- [ ] **WhatsApp (34) 3099-0502** → é número fixo. Link `wa.me/553430990502` já está ativo; confirmar que esse número usa WhatsApp Business.
- [ ] **Chave Pix (34) 9999-9999** → formato inválido para chave de telefone (celular exige 9 dígitos: +55 34 9XXXX-XXXX) e parece um número de exemplo. A cópia está desativada. Após confirmar: em `index.html`, objeto `PIX`, preencher `exibicao`, `valor` (ex.: `+5534999999999`) e `validada: true`.
- [ ] **Nome do favorecido Pix** (opcional; não exibido).

## Dados ainda não fornecidos (cartões "Em breve")
- [ ] Link de avaliação do Google
- [ ] Endereço + link do Google Maps
- [ ] Horário de funcionamento

Para ativar um cartão: trocar `<div class="card card--breve">` por `<a class="card" href="..." target="_blank" rel="noopener noreferrer">`, remover o `<span class="selo">` e adicionar a seta.
