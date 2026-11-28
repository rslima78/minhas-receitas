# Otimização — receitasBOB (Minhas Receitas)

> Plano gerado a partir do relatório de análise de 16/11/2026. Um item por vez.

**O que é:** SPA mobile de receitas num único `index.html`, sem dependências: lista de compras, modo passo-a-passo com timer, edição local e import/export do `receitas.md`. Publicado via GitHub (`rslima78/minhas-receitas`).

## Como usar

1. Escolha **um** item da lista abaixo (comece pelos 🔴/🟠).
2. Copie o prompt abaixo, troque `N` pelo número do item e envie ao Claude **com esta pasta aberta**.
3. Ao terminar, o item será marcado como `[x]` neste arquivo.

```text
Leia o arquivo otimização.md desta pasta e implemente o item N.

Antes de alterar qualquer arquivo:
1. Leia o código atual dos arquivos citados no item (ele pode ter mudado desde que este plano foi escrito).
2. Me diga, em poucas linhas, exatamente o que será modificado, em quais arquivos, e os efeitos colaterais
   (dados já salvos, deploy, compatibilidade, algo que deixará de funcionar).
3. Se o item tiver "Decisões", ou se algo estiver ambíguo, faça as perguntas e ESPERE minha resposta.
4. Só implemente depois que eu confirmar.

Depois de implementar:
- Rode o build/testes/lint que o projeto tiver e me mostre o resultado; se não houver teste, diga como você verificou.
- Marque o item como [x] neste otimização.md, com a data e um resumo de uma linha do que foi feito.
- Não faça commit nem deploy sem eu pedir.
```

## ✋ Pendências manuais (só você pode fazer)

- [ ] Enquanto o item 1 não for feito, exporte as receitas editadas no celular de vez em quando.

## Itens

Legenda: 🔴 crítico · 🟠 importante · 🟡 melhoria · ℹ️ ideia

### [ ] 1. 🟠 Mesclar receitas novas do servidor automaticamente

- **Problema:** O app prioriza o `localStorage`; receitas novas no `receitas.md` só aparecem com "Recarregar do servidor" (que pode descartar edições locais).
- **O que fazer:** Ao abrir, buscar o `receitas.md` e adicionar receitas que ainda não existem localmente (por id/título), sem sobrescrever as editadas.
- **Arquivos:** `index.html` (camada de dados, init assíncrono)
- **Decisões (perguntar antes):** Como identificar a mesma receita: pelo título ou criar um id fixo no Markdown?

### [ ] 2. 🟠 Funcionar offline / instalar como app

- **Problema:** Sem manifest nem service worker.
- **O que fazer:** Adicionar `manifest.webmanifest`, ícones PNG 192/512 e um service worker *network-first* para `index.html`/`receitas.md` com versão de cache.
- **Arquivos:** `index.html`, novos `manifest.webmanifest`, `sw.js`, ícones

### [ ] 3. 🟡 Backup das edições locais

- **Problema:** Edições ficam só no navegador.
- **O que fazer:** Lembrete visual quando houver edições não exportadas há mais de X dias.
- **Arquivos:** `index.html`
- **Decisões (perguntar antes):** Quantos dias para o lembrete?

### [ ] 4. 🟡 Escapar o emoji no fallback da imagem

- **Problema:** `r.emoji` entra cru dentro do `onerror` da imagem.
- **O que fazer:** Trocar o `onerror` inline por listener que cria o elemento com `textContent`.
- **Arquivos:** `index.html` (render da grade)

---

## Histórico

| Data | Item | Resumo |
|---|---|---|
