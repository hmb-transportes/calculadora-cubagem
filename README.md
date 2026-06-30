# Calculadora de Cubagem - HMB Track

Calculadora moderna e responsiva para cálculo de peso cubado, desenvolvida com React, Vite, TailwindCSS e Lucide Icons.

## 🚀 Funcionalidades

- **Cálculo automático em tempo real**: Os resultados são atualizados instantaneamente conforme você digita
- **Interface moderna**: Design limpo com cards, bordas arredondadas e sombras suaves
- **Tema HMB Track**: Cores azul e branco seguindo o padrão visual da marca
- **Totalmente responsivo**: Funciona perfeitamente em celulares e computadores
- **Validação de entrada**: Impede valores negativos
- **Suporte a decimais**: Aceita números com vírgula ou ponto
- **Botão de limpar**: Limpa todos os campos com um clique
- **Botão de copiar**: Copia o resultado formatado para a área de transferência
- **Animações suaves**: Transições elegantes para melhor experiência do usuário

## 📦 Como Instalar

### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn

### Passos

1. Clone ou baixe este repositório
2. Navegue até a pasta do projeto:
   ```bash
   cd calculadora-cubagem
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```

## 🎯 Como Usar

### Modo Desenvolvimento

Para iniciar o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`

### Modo Produção

Para criar a versão de produção:

```bash
npm run build
```

Os arquivos otimizados serão gerados na pasta `dist`

Para pré-visualizar a versão de produção:

```bash
npm run preview
```

## 📱 Como Fazer Deploy

### Vercel (Recomendado)

1. Crie uma conta em [vercel.com](https://vercel.com)
2. Instale a CLI do Vercel:
   ```bash
   npm i -g vercel
   ```
3. Na pasta do projeto, execute:
   ```bash
   vercel
   ```
4. Siga as instruções no terminal

### Netlify

1. Crie uma conta em [netlify.com](https://netlify.com)
2. Instale a CLI do Netlify:
   ```bash
   npm i -g netlify-cli
   ```
3. Faça o build do projeto:
   ```bash
   npm run build
   ```
4. Deploy:
   ```bash
   netlify deploy --prod --dir=dist
   ```

### GitHub Pages

1. Crie um repositório no GitHub
2. Faça push do código para o repositório
3. Vá em Settings > Pages
4. Em "Build and deployment", selecione "Source" como "GitHub Actions"
5. Crie um arquivo `.github/workflows/deploy.yml` com o seguinte conteúdo:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## 🧮 Fórmula de Cálculo

**Metros Cúbicos** = Altura × Largura × Comprimento

**Peso Cubado** = Metros Cúbicos × 300

O fator de cubagem padrão utilizado é 300 kg/m³.

## 🎨 Tecnologias Utilizadas

- **React 18** - Biblioteca JavaScript para construção de interfaces
- **Vite** - Build tool rápido e moderno
- **TailwindCSS** - Framework CSS utilitário
- **Lucide React** - Biblioteca de ícones modernos

## 📁 Estrutura do Projeto

```
calculadora-cubagem/
├── src/
│   ├── App.jsx          # Componente principal da calculadora
│   ├── main.jsx         # Ponto de entrada da aplicação
│   └── index.css        # Estilos globais com Tailwind
├── index.html           # Template HTML
├── package.json         # Dependências do projeto
├── vite.config.js       # Configuração do Vite
├── tailwind.config.js   # Configuração do TailwindCSS
├── postcss.config.js    # Configuração do PostCSS
└── README.md            # Este arquivo
```

## 📄 Licença

Este projeto foi desenvolvido para HMB Track.

## 👨‍💻 Desenvolvimento

Desenvolvido com ❤️ para HMB Track
