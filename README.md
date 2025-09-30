# Sistema PDV - Mercadinho Los Chicos

Sistema de Ponto de Venda desenvolvido em Vue.js 3 com integração ao backend Django.

## Funcionalidades

- Autenticação de usuários com JWT
- Catálogo de produtos com busca e filtros
- Carrinho de compras interativo
- Controle de estoque em tempo real
- Finalização de vendas com múltiplas formas de pagamento
- Sistema de descontos
- Interface responsiva e moderna

## Tecnologias Utilizadas

- **Vue.js 3** - Framework JavaScript reativo
- **Axios** - Cliente HTTP para requisições à API
- **Tailwind CSS** - Framework CSS utilitário
- **CDN** - Todos os recursos carregados via CDN (sem build necessário)

## Como Executar

### Opção 1: Direto no Navegador (Recomendado)
\`\`\`bash
# Simplesmente abra o arquivo index.html no navegador
open index.html
\`\`\`

### Opção 2: Com Servidor Local
\`\`\`bash
# Python 3
python -m http.server 8080

# Node.js
npx serve

# Acesse: http://localhost:8080
\`\`\`

## Configuração

### Backend API

O sistema está configurado para conectar ao backend Django em:
\`\`\`javascript
const API_BASE_URL = 'http://localhost:8000/api';
\`\`\`

Para alterar a URL da API, edite a variável `API_BASE_URL` no arquivo `index.html`.

### Certifique-se de que:
1. O backend Django está rodando
2. A URL da API está correta
3. O CORS está configurado no backend para aceitar requisições do frontend

## API Backend Esperada

O sistema espera os seguintes endpoints:

### Autenticação
- `POST /api/token/` - Login (retorna access e refresh tokens)

### Produtos
- `GET /api/produtos/` - Lista todos os produtos
- `GET /api/categorias/` - Lista todas as categorias

### Vendas
- `POST /api/vendas/` - Cria uma nova venda

### Formato de Venda
\`\`\`json
{
  "cliente": "Nome do Cliente",
  "forma_pagamento": "dinheiro|cartao_credito|cartao_debito|pix",
  "desconto": 0.00,
  "itens": [
    {
      "produto_id": 1,
      "quantidade": 2,
      "preco_unitario": 25.90
    }
  ]
}
\`\`\`

## Estrutura do Projeto

\`\`\`
/
├── index.html          # Aplicação Vue.js completa
├── README.md          # Documentação
└── package.json       # Dependências (opcional)
\`\`\`

## Recursos da Interface

- Design moderno com gradientes e sombras
- Notificações toast para feedback do usuário
- Animações suaves de transição
- Grid responsivo de produtos
- Carrinho lateral fixo
- Busca em tempo real
- Filtros por categoria
- Indicadores visuais de estoque baixo
- Formatação de moeda em Real (R$)
- Atualização automática de estoque após vendas

## Fluxo de Uso

1. **Login**: Faça login com suas credenciais do Django
2. **Produtos**: Navegue pelos produtos usando busca e filtros
3. **Carrinho**: Clique nos produtos para adicionar ao carrinho
4. **Ajustes**: Altere quantidades ou remova itens do carrinho
5. **Finalizar**: Preencha os dados da venda e finalize
6. **Confirmação**: Receba feedback visual da venda concluída

## Solução de Problemas

### Erro de Conexão com API
- Verifique se o backend está rodando
- Confirme a URL da API no código
- Verifique as configurações de CORS no backend

### Erro de Autenticação
- Verifique suas credenciais
- Confirme que o endpoint `/api/token/` está funcionando
- Limpe o localStorage do navegador se necessário

### Produtos não aparecem
- Verifique o console do navegador para erros
- Confirme que o endpoint `/api/produtos/` retorna dados
- Verifique se o token JWT está sendo enviado corretamente

## Licença

Sistema desenvolvido para o Mercadinho Los Chicos.
