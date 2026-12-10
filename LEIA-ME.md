# Site — Maria Paula Beletti, Fonoaudióloga

Site estático (HTML + CSS + JS puro, sem build). Para publicar na Hostinger, basta enviar o conteúdo desta pasta para `public_html`.

```
index.html          página principal
privacidade.html    política de privacidade
css/style.css       todo o visual (cores no topo, em :root)
js/main.js          menu mobile e animações leves
assets/img/         logo original (sem alterações) e fotos
```

## O que ainda falta preencher

Os campos provisórios aparecem no site em **lilás tracejado** e estão marcados no HTML com `PREENCHER` ou com a classe `todo`.

- [ ] Logo em alta resolução: o arquivo atual tem só 150×150 px. Substituir `assets/img/logo-reafeta.png` pelo original, com o mesmo nome.
- [ ] Formação, faculdade, registro CRFa, especializações, cursos, experiência (seção "Sobre mim")
- [ ] Texto de trajetória e abordagem de atendimento, nas palavras da Maria Paula
- [ ] CRFa no rodapé
- [ ] Local / formato de atendimento (consultório, domiciliar, online) e detalhes da primeira avaliação (FAQ)
- [ ] Domínio: adicionar `<link rel="canonical">` e `og:url` no `<head>`

## Como trocar uma foto

1. Exporte a foto em **WebP**, com cerca de 1200 px no lado maior e qualidade 75 a 80. Use, por exemplo, squoosh.app.
2. Salve em `assets/img/fotos/` com o nome indicado no comentário acima de cada espaço (`retrato-principal.webp`, `sobre.webp`, `avc.webp`...).
3. No `index.html`, troque o `<div class="... ph" ...>...</div>` pelo `<img>` do comentário e escreva um `alt` descritivo.
   - Na primeira tela (retrato principal), use `fetchpriority="high"` e **não** use `loading="lazy"`.
   - Nas demais, use `loading="lazy" decoding="async"`.

Use apenas fotos autorizadas pela Maria Paula, sem pacientes identificáveis.

## Regras do projeto

- Único Instagram no site: **@maria.paulafonoaudiologia**. O perfil pessoal não deve aparecer.
- WhatsApp: `https://wa.me/5519997749822?text=...` com a mensagem padrão. O mesmo link se repete em vários botões: para alterar, use "localizar e substituir".
