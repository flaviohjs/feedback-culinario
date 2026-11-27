# Feedback Culinário

Aplicativo web para coletar a opinião das pessoas sobre a refeição e os pratos de um restaurante, pensado para rodar em um **tablet de 8 polegadas na horizontal**, compartilhado no salão. Inclui um painel administrativo com resultados, gestão de pratos e relatório em CSV.

> Projeto de demonstração. Os dados ficam no navegador (localStorage) e os pratos são fictícios.

**Demonstração:** _adicione aqui o link do GitHub Pages depois de publicar_

## Tecnologias

React 19, TypeScript, Vite, React Router e Vitest. Publicação automática no GitHub Pages com GitHub Actions.

## Como rodar

```bash
npm install
npm run dev      # desenvolvimento em http://localhost:5173
npm test         # testes
npm run build    # verifica os tipos e gera a pasta dist
```

- Tela de votação: `#/`
- Painel administrativo: `#/admin` (PIN de demonstração `1234`, ou o valor de `VITE_ADMIN_PIN`)

## Estrutura

```
src/
  config.ts        textos, níveis de avaliação, tempo de inatividade e dados de exemplo
  types.ts         tipos e o contrato Repository
  repository.ts    persistência (hoje: localStorage)
  csv.ts           geração e download do relatório
  pages/           Voting (tablet) e Admin (painel)
  components/      Header
  styles.css       tema (cores em variáveis no topo do arquivo)
```

## Decisões de projeto

- **Uso em equipamento compartilhado.** Cada pessoa vota e toca em "Finalizar", ou a tela volta ao início sozinha após 20 segundos sem toques. Por isso não há limite de um voto por dispositivo.
- **Interface de persistência (`Repository`).** As telas não sabem onde os dados ficam. Trocar o `localStorage` por uma API ou banco de dados exige só uma nova implementação do contrato.
- **Auditoria.** O painel mostra o horário dos últimos votos e avisa quando chegam muitos votos em poucos segundos.
- **Relatório confiável.** O CSV começa com BOM (acentos corretos no Excel), escapa aspas e neutraliza valores que o Excel interpretaria como fórmula.
- **Rotas com `HashRouter`.** Funciona em hospedagem estática, sem configuração no servidor.
- **Acessibilidade.** Alvos de toque grandes, foco visível, texto legível à distância e `aria-live` nos avisos.

## Limitações conhecidas

- O PIN do painel fica visível no código enviado ao navegador. É só para demonstração. Em produção, a autenticação precisa ser feita no servidor.
- Com `localStorage`, cada aparelho guarda os seus próprios votos. Para consolidar votos de vários aparelhos, é preciso um backend.

## Próximos passos

- Implementação de `Repository` com API ou banco de dados (por exemplo, Supabase).
- Fila de votos para funcionar sem internet e sincronizar depois.
- Login de verdade no painel.
- Modo quiosque: no Android, use a fixação de tela ou um navegador de quiosque, com o app em tela cheia.

## Publicação no GitHub Pages

1. Envie o projeto para um repositório no GitHub (branch `main`).
2. Em **Settings > Pages**, escolha **Source: GitHub Actions**.
3. O workflow em `.github/workflows/deploy.yml` instala, testa, gera o build e publica a cada envio.
