# 💱 Conversor de Moedas em Tempo Real

Aplicação web full-stack para conversão de moedas e criptoativos com cotações atualizadas em tempo real, variação diária, máximas/mínimas 
e gráfico histórico interativo.

🔗 **Acesse o projeto no ar:** [Conversor de Moedas (Render)](https://vscode-zrg8.onrender.com)


## ✨ Funcionalidades

- **Conversão em Tempo Real:** Suporte para Real (BRL), Dólar (USD), Euro (EUR), Bitcoin (BTC), Yuan (CNY), Libra Esterlina (GBP) e
  Iene Japonês (JPY).

- **Indicadores de Mercado:** Exibição da variação percentual diária (`▲` / `▼`) e valores mínimo e máximo do dia, inclusive em conversões
  cruzadas entre moedas estrangeiras.
  
- **Gráfico Histórico Interativo:** Visualização da tendência de preços nos períodos de **7D, 15D, 30D e 60D** com Chart.js.
- 
- **Atalhos Rápidos & UX:** Botões de incremento rápido (`+10`, `+50`, `+100`), limpeza instantânea, inversão de moedas (`⇄`), validação
  online e ícones vetoriais SVG locais.
  
- **Performance & Resiliência:** Atualização automática a cada 60 segundos com cache em memória no back-end para evitar bloqueios de limite
   de requisição da API.


## 🛠️ Tecnologias Utilizadas

- **Front-end:** HTML5 semântico, CSS3 (Flexbox, tema escuro responsivo) e JavaScript (ES6+, Fetch API, Chart.js).
- **Back-end:** Node.js e Express.
- **API de Cotações:** AwesomeAPI Economia.
- **Deploy:** Render.
  

## 🚀 Como rodar localmente

1. Clone este repositório:
   ```bash
   git clone https://github.com/murilobraitt/conversor-de-moedas.git
   
2. Acesse a pasta do projeto:
   ```bash
   cd conversor-de-moedas
   
3. Instale as dependências:
   ```bash
   npm install
   
4. Inicie o servidor:
   ```bash
   npm start
   
5. Abra no navegador: `http://localhost:3000`
