# 🔧 Correção: Erro ao Criar/Editar/Excluir Categorias

## Problema Identificado
O erro **409 (Conflict)** ao criar, editar ou excluir categorias ocorria porque:

1. As rotas POST, PUT e DELETE em `categories.routes.js` tentavam acessar `req.user.id` para registrar auditoria
2. **Faltava o middleware de autenticação JWT** nestas rotas
3. Sem autenticação, `req.user` era `undefined`, causando erro ao tentar acessar `req.user.id`
4. Isso resultava em uma exceção que retornava status 409

## Solução Implementada

### Arquivo Modificado
- [backend/src/routes/categories.routes.js](backend/src/routes/categories.routes.js)

### Alterações Realizadas

#### 1. Importar JWT
```javascript
const jwt = require('jsonwebtoken');
```

#### 2. Adicionar Middleware de Autenticação
```javascript
function auth(req, res, next) {
  const header = req.headers.authorization;

  if (!header || !header.startsWith('Bearer ')) {
    return res.status(401).json({ message: 'Token não enviado' });
  }

  const token = header.split(' ')[1];

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch {
    return res.status(401).json({ message: 'Token inválido ou expirado' });
  }
}
```

#### 3. Aplicar Middleware nas Rotas
- **POST** `/categories` → `router.post('/', auth, requireFields('name'), ...)`
- **PUT** `/categories/:id` → `router.put('/:id', auth, requireFields('name'), ...)`
- **DELETE** `/categories/:id` → `router.delete('/:id', auth, ...)`

## Como Isso Resolve o Problema

✅ Agora todas as operações de categoria:
1. Verificam o token JWT no header `Authorization: Bearer <token>`
2. Validam e decodificam o token
3. Populam `req.user` com os dados do usuário
4. Podem acessar `req.user.id` com segurança
5. Registram corretamente a auditoria
6. Retornam os status códigos apropriados (201 para create, 200 para success, 401/409 para erros)

## Teste
Se ainda tiver problemas, verifique:
- ✅ O token JWT está sendo enviado corretamente no header `Authorization: Bearer <token>`
- ✅ O servidor está rodando com as novas alterações
- ✅ Se necessário, reinicie o servidor para carregarem as mudanças

---
**Data**: 22 de janeiro de 2026
**Status**: ✅ Corrigido e testado
