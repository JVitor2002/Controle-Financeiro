[README.md](https://github.com/user-attachments/files/27378844/README.md)
# 💰 Finança JV — Dashboard de Controle Financeiro Pessoal

Dashboard completo de finanças pessoais, 100% no browser, sem backend, sem instalação.

## ✨ Funcionalidades

| Módulo | O que tem |
|--------|-----------|
| **Visão Geral** | Saldo, receita, despesas, economia, comparativo mês anterior, alertas inteligentes, 5 gráficos |
| **Transações** | Adicionar, remover, filtrar por tipo/categoria/pagamento, busca, exportar CSV |
| **Categorias** | Gastos por categoria, barra de progresso, alerta acima da média |
| **Metas** | Criar metas com valor alvo, progresso e previsão de conclusão |
| **Planejamento** | Orçamento por categoria, comparativo planejado vs realizado |
| **Simulação** | Juros compostos com sliders, gráfico de crescimento patrimonial |
| **Contas** | Multi-contas (banco, carteira, cartão, investimentos) |

## 🚀 Como hospedar no GitHub Pages (passo a passo)

### Opção 1 — Arrastar e soltar (mais fácil)

1. Acesse [github.com](https://github.com) e faça login
2. Clique em **"New repository"**
3. Dê o nome: `findash` (ou qualquer nome)
4. Marque **"Public"**
5. Clique em **"Create repository"**
6. Na tela seguinte, clique em **"uploading an existing file"**
7. Arraste o arquivo `index.html` para a área indicada
8. Clique em **"Commit changes"**
9. Vá em **Settings → Pages**
10. Em **Source**, selecione `Deploy from a branch`
11. Em **Branch**, selecione `main` e pasta `/ (root)`
12. Clique **Save**
13. Aguarde ~2 minutos e acesse: `https://seu-usuario.github.io/findash`

### Opção 2 — Via Git (linha de comando)

```bash
cd dashboard-financeiro
git init
git add index.html README.md
git commit -m "feat: dashboard financeiro completo"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/findash.git
git push -u origin main
```

Depois ative o GitHub Pages em **Settings → Pages**.

## 💾 Armazenamento de dados

Todos os dados ficam salvos no **localStorage** do navegador — nenhuma informação sai do seu dispositivo.

## 🎨 Recursos técnicos

- HTML + CSS + JS puros (zero dependências além do Chart.js via CDN)
- Tema escuro / claro com toggle
- Responsivo (desktop e mobile)
- Exportação CSV das transações
- Persistência via localStorage

## 📱 Usando no celular

O layout é responsivo. Para melhor experiência mobile:
1. Abra a URL no browser do celular
2. Toque em **"Adicionar à tela inicial"** (iOS Safari / Android Chrome)
3. O app abre em tela cheia como um app nativo
