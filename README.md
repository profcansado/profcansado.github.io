# Página de vendas — Pack Professor Cansado (GitHub Pages)

Migração da página de vendas A (artefato Muse) para o GitHub Pages, a pedido do Igor:
o endereço `muse.ai/s/...` é longo demais para a bio do Threads. A página do Muse
continua no ar como backup — **não** despublicar.

## URL final

**https://profcansado.github.io/** (site de usuário; repositório `profcansado.github.io`)

Verificado em 09/12/2026: `https://profcansado.github.io/` retorna 404 hoje, ou seja,
o repositório ainda não existe — o nome está livre para criar.

## Conteúdo

- `index.html` (2,36 MB) — exportação fiel da página de vendas A: indigo `#1E2A6E`,
  amarelo `#FFC400`, CTA verde, hero "O ano inteiro planejado.", 142 volumes,
  710 planejamentos, 16 extras, 158 materiais, plataforma com 3.500 planejamentos,
  R$ 37, pagamento único, "disponível agora". Copy, preço, números e botões
  **inalterados**. PDF da amostra (28 páginas) embutido em base64 no próprio HTML.
- `assets/amostra/pg-01.jpg` … `pg-12.jpg` — 12 páginas de prévia do visualizador,
  geradas do PDF `amostra-gratis-pack-professor-cansado.pdf` (110 dpi).
- `.nojekyll` — desativa o Jekyll do GitHub Pages.

## Verificações feitas localmente (09/12/2026)

- HTML parseado sem erros, sem tags abertas.
- 0 referências a `muse.ai` dentro da página.
- 4 links de compra para o checkout Kiwify `https://pay.kiwify.com.br/4kQTIrc`.
- PDF embutido byte-idêntico ao `amostra-gratis-pack-professor-cansado.pdf` (28 páginas).
- Servidor local: `index.html` 200, `pg-01.jpg` 200, `pg-12.jpg` 200.
- Dependências externas restantes: Google Fonts (Archivo) — funciona no GitHub Pages.

## Publicação — comandos exatos (o agente principal executa; precisa do token)

**1. Criar o repositório** no navegador do Igor (github.com/profcansado):
novo repositório público chamado `profcansado.github.io` (sem README, sem .gitignore).

**2. Obter o token** no navegador do Igor (mesmo fluxo usado na plataforma):
Settings → Developer settings → Personal access tokens → Tokens (classic) →
criar `muse-push-vendas`, escopo `repo`, copiar o valor (ele só aparece uma vez).

**3. Push:**

```bash
cd ~/workspace/pack-professor-cansado/site-vendas
git init -b main
git add index.html assets .nojekyll README.md
git commit -m "Página de vendas Pack Professor Cansado (GitHub Pages)"
git remote add origin https://github.com/profcansado/profcansado.github.io.git
git push -u origin main
# usuário: profcansado · senha: <token muse-push-vendas>
```

**4. Ativar/verificar o Pages:** repositório → Settings → Pages → Source:
"Deploy from a branch", Branch `main`, pasta `/ (root)` → Save.
(O site de usuário normalmente publica sozinho ao criar o repo; confirmar que
a página abre.)

**5. Apagar o token** depois do push (Settings → Developer settings → Tokens).

**6. Verificar ao vivo:** `curl -s https://profcansado.github.io/ | grep -c
pay.kiwify.com.br/4kQTIrc` deve dar 4; abrir a página e testar o visualizador
da amostra e um botão de compra.

## Depois da publicação (não incluso aqui)

Atualizar os lugares que apontam para o endereço longo do Muse:
- Bio do Threads @profcansado → https://profcansado.github.io/
- Beacons, link 3 ("Pack Professor Cansado — R$ 37") → https://profcansado.github.io/
- Botões de compra do blog (40 ocorrências do URL muse.ai em `~/workspace/blog-professor-cansado/`)
- Kiwify, link de vendas `https://kiwify.app/LRrsXJr` (destino atual: página muse.ai)

## Não mexer

- Repositório da plataforma do comprador (`profcansado/pack-professor-cansado`) — intocado.
- Página do Muse (artefato `pagina-de-vendas-pack-professor-cansado`) — continua no ar como backup.
