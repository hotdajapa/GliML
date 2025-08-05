# GlicoMax Website

Este é o website oficial do produto GlicoMax - Medidor a Laser Não Invasivo para monitoramento de glicose.

## Sobre o Projeto

O site apresenta o produto GlicoMax Siemens, um medidor de glicose não invasivo com tecnologia alemã e precisão de 99,9%. O website foi desenvolvido como uma landing page de e-commerce com design responsivo e otimizado para conversões.

## Estrutura do Projeto

```
website-project/
├── index.html          # Página principal
├── css/               # Arquivos de estilo
│   ├── theme.css      # CSS principal do tema
│   └── all.min.css    # Font Awesome icons
├── js/                # Scripts JavaScript
│   ├── theme.js       # JavaScript principal
│   ├── jquery-3.6.0.min.js
│   └── outros scripts...
├── images/            # Imagens do produto
├── fonts/             # Fontes customizadas
├── package.json       # Configurações do projeto
└── README.md          # Este arquivo
```

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript
- Font Awesome
- jQuery
- Design Responsivo

## Como Executar Localmente

1. Clone ou baixe o projeto
2. Navegue até o diretório do projeto
3. Execute um servidor HTTP local:

```bash
# Usando Python 3
python3 -m http.server 3000

# Ou usando Node.js (se tiver o http-server instalado)
npx http-server -p 3000
```

4. Abra o navegador e acesse: `http://localhost:3000`

## Deploy no Vercel

### Pré-requisitos

1. Conta no [Vercel](https://vercel.com)
2. Conta no [GitHub](https://github.com) (recomendado)

### Método 1: Deploy via GitHub (Recomendado)

1. **Criar repositório no GitHub:**
   - Acesse [GitHub](https://github.com) e faça login
   - Clique em "New repository"
   - Nomeie o repositório (ex: "glicomax-website")
   - Marque como "Public" ou "Private"
   - Clique em "Create repository"

2. **Fazer upload dos arquivos:**
   - Faça upload de todos os arquivos do projeto para o repositório
   - Ou use Git se estiver familiarizado:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/SEU_USUARIO/glicomax-website.git
   git push -u origin main
   ```

3. **Conectar ao Vercel:**
   - Acesse [Vercel](https://vercel.com) e faça login
   - Clique em "New Project"
   - Conecte sua conta do GitHub
   - Selecione o repositório "glicomax-website"
   - Clique em "Import"

4. **Configurar o deploy:**
   - Framework Preset: "Other"
   - Root Directory: "./" (raiz)
   - Build Command: deixe vazio (não é necessário para site estático)
   - Output Directory: "./" (raiz)
   - Install Command: deixe vazio

5. **Finalizar:**
   - Clique em "Deploy"
   - Aguarde o processo de build e deploy
   - Seu site estará disponível em uma URL como: `https://glicomax-website.vercel.app`

### Método 2: Deploy via CLI do Vercel

1. **Instalar Vercel CLI:**
```bash
npm i -g vercel
```

2. **Fazer login:**
```bash
vercel login
```

3. **Deploy:**
```bash
cd website-project
vercel
```

4. **Seguir as instruções:**
   - Confirme o diretório do projeto
   - Escolha "N" para link com projeto existente
   - Digite o nome do projeto
   - Confirme o diretório como "./website-project"

### Método 3: Deploy via Interface Web (Drag & Drop)

1. Acesse [Vercel](https://vercel.com) e faça login
2. Clique em "New Project"
3. Selecione "Browse All Templates" ou "Import Git Repository"
4. Arraste e solte a pasta do projeto na área indicada
5. Configure as opções se necessário
6. Clique em "Deploy"

## Configurações Importantes

### Arquivo vercel.json (Opcional)

Se necessário, você pode criar um arquivo `vercel.json` na raiz do projeto para configurações específicas:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "**/*",
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/$1"
    }
  ]
}
```

### Domínio Personalizado

Após o deploy, você pode configurar um domínio personalizado:

1. No painel do Vercel, acesse seu projeto
2. Vá para a aba "Settings"
3. Clique em "Domains"
4. Adicione seu domínio personalizado
5. Configure os DNS conforme as instruções

## Otimizações Realizadas

- Remoção de scripts problemáticos
- Correção de links quebrados
- Otimização de carregamento de recursos
- Estrutura de diretórios organizada
- Compatibilidade com deploy estático

## Suporte

Para dúvidas sobre o deploy ou funcionamento do site, consulte:

- [Documentação do Vercel](https://vercel.com/docs)
- [Guias de Deploy](https://vercel.com/guides)

## Licença

Este projeto é propriedade da equipe GlicoMax.

