# ABBA Supply — Migração para Servidor Interno

**Data:** 2026-11-30  
**Responsável:** Compras ABBA Química  
**Origem:** https://compras-abba.github.io/abba-supply  
**Destino:** http://compras.abbaquimica.com.br:8080

---

## O que foi feito

Foi adicionado um **bloco de redirecionamento** no topo do `index.html` (antes da tag `<meta charset>`). O bloco:

1. Exibe uma tela de aviso azul com a mensagem **"Este sistema foi migrado para servidor interno!"**
2. Aguarda 2,5 segundos e redireciona automaticamente via `window.location.replace()` para `http://compras.abbaquimica.com.br:8080`
3. Oferece um link manual caso o redirecionamento não funcione

**Nenhum arquivo foi apagado, renomeado ou movido.** O GitHub Pages continua publicando normalmente — o próprio `index.html` é quem redireciona.

---

## Localização do bloco no index.html

O bloco está entre os comentários:

```
<!-- BLOCO DE MIGRAÇÃO — REMOVA ESTE BLOCO INTEIRO PARA REVERTER -->
...
<!-- FIM DO BLOCO DE MIGRAÇÃO -->
```

Ele fica nas primeiras linhas do arquivo, logo abaixo de `<head>` e antes do `<meta charset>`.

---

## Rollback — como reverter para o GitHub Pages

Abra `C:\Users\COMPRAS\Desktop\abbasupply\index.html` e **remova** as linhas entre (e incluindo) os dois comentários:

```html
<!-- ============================================================
  BLOCO DE MIGRAÇÃO — REMOVA ESTE BLOCO INTEIRO PARA REVERTER
  ...
  ============================================================ -->
<script>
(function(){
  ...
})();
</script>
<!-- FIM DO BLOCO DE MIGRAÇÃO ================================= -->
```

Depois:

```powershell
cd C:\Users\COMPRAS\Desktop\abbasupply
git add index.html
git commit -m "revert: remove bloco de migracao, volta ao GitHub Pages"
git push
```

Em ~2 minutos o GitHub Pages volta a servir o sistema normalmente em:  
https://compras-abba.github.io/abba-supply

---

## Notas técnicas

| Item | Detalhe |
|------|---------|
| Método de redirect | `window.location.replace()` — não deixa a página do GitHub no histórico do browser |
| Delay antes do redirect | 2 500 ms (exibe o aviso antes de redirecionar) |
| Fallback | Link clicável manual na tela de aviso |
| Impacto no servidor GitHub Pages | Nenhum — o GitHub continua publicando o arquivo normalmente |
| Impacto no Supabase | Nenhum — o banco de dados não foi alterado |
| Reversibilidade | Total — um commit reverte tudo |
