# Guia Rápido de Deploy no Vercel

## 🚀 Método Mais Simples (Recomendado)

### 1. Preparar os Arquivos
- Certifique-se de que todos os arquivos estão na pasta do projeto
- Verifique se o arquivo `index.html` está na raiz

### 2. Acessar o Vercel
- Vá para [vercel.com](https://vercel.com)
- Faça login ou crie uma conta gratuita

### 3. Fazer Deploy
- Clique em **"New Project"**
- Selecione **"Browse All Templates"**
- Arraste e solte a pasta inteira do projeto na área indicada
- Aguarde o upload completar

### 4. Configurar (se necessário)
- **Project Name**: `glicomax-website` (ou outro nome de sua escolha)
- **Framework Preset**: Deixe como "Other"
- **Root Directory**: `./` (raiz)
- **Build Command**: Deixe vazio
- **Output Directory**: `./` (raiz)

### 5. Deploy
- Clique em **"Deploy"**
- Aguarde alguns minutos
- Seu site estará online!

## 📱 Resultado

Após o deploy, você receberá:
- **URL do site**: `https://seu-projeto.vercel.app`
- **Painel de controle** para gerenciar o site
- **Atualizações automáticas** (se conectar com GitHub)

## 🔄 Para Atualizar o Site

### Método 1: Novo Deploy
- Repita o processo acima com os arquivos atualizados

### Método 2: GitHub (Automático)
- Conecte o projeto ao GitHub
- Toda vez que fizer alterações no repositório, o site será atualizado automaticamente

## ⚡ Dicas Importantes

1. **Arquivos obrigatórios na raiz:**
   - `index.html`
   - `package.json`
   - `vercel.json` (já incluído)

2. **Estrutura de pastas:**
   ```
   projeto/
   ├── index.html
   ├── css/
   ├── js/
   ├── images/
   └── fonts/
   ```

3. **Domínio personalizado:**
   - Pode ser configurado depois no painel do Vercel
   - Exemplo: `www.seusite.com.br`

## 🆘 Problemas Comuns

### Site não carrega
- Verifique se o `index.html` está na raiz
- Confirme se não há erros no console do navegador

### Imagens não aparecem
- Verifique se os caminhos das imagens estão corretos
- Certifique-se de que a pasta `images/` foi incluída no upload

### CSS não funciona
- Confirme se a pasta `css/` está presente
- Verifique os links no HTML

## 📞 Suporte

- **Documentação Vercel**: [vercel.com/docs](https://vercel.com/docs)
- **Status do Vercel**: [vercel-status.com](https://vercel-status.com)

---

**✅ Seu site estará online em menos de 5 minutos!**

