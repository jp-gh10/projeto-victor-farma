# ✅ CORREÇÃO COMPLETA: Erro 409 ao Criar Categorias

## 🐛 Problemas Identificados

### 1. **Categoria "Medicamentos" com `active = 0`**
- A categoria foi deletada via soft delete (`active = 0`)
- A verificação de duplicatas **não filtrava por `active = 1`**
- Portanto, ao tentar criar "Medicamentos", encontrava a categoria deletada e retornava erro 409

### 2. **Race Condition na Inicialização da Pool**
- `initializePool()` é assíncrona mas era chamada **sem `await`**
- Quando o código tentava fazer queries, `isConnected` ainda era `false`
- A pool era criada, mas o teste de conexão ainda não havia terminado
- Resultado: **aplicação caía no fallback com mock database**, que retornava dados antigos

## ✨ Soluções Implementadas

### Arquivo 1: [backend/src/routes/categories.routes.js](backend/src/routes/categories.routes.js)

#### Alteração 1: Importar JWT
```javascript
const jwt = require('jsonwebtoken');
```

#### Alteração 2: Adicionar middleware de autenticação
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

#### Alteração 3: Aplicar middleware nas rotas
- `router.post('/', auth, requireFields('name'), ...)`
- `router.put('/:id', auth, requireFields('name'), ...)`
- `router.delete('/:id', auth, ...)`

#### Alteração 4: Corrigir verificação de duplicatas
```javascript
// ANTES
const [existing] = await pool.query(
  'SELECT id FROM categories WHERE name = ?',
  [name.trim()]
);

// DEPOIS (filtra por active = 1)
const [existing] = await pool.query(
  'SELECT id FROM categories WHERE name = ? AND active = 1',
  [name.trim()]
);
```

### Arquivo 2: [backend/src/config/database.js](backend/src/config/database.js)

#### Alteração: Corrigir race condition

**ANTES:**
```javascript
let initPromise;

// ...código...

// Inicializar pool
initializePool(); // ❌ Sem await - race condition!

module.exports = wrappedPool;
```

**DEPOIS:**
```javascript
let initPromise;

// ...código...

// Armazenar promise para esperar depois
initPromise = initializePool();

module.exports = wrappedPool;

// Na função query:
async query(sql, params = []) {
  // Garantir que a inicialização foi concluída
  if (initPromise) {
    await initPromise; // ✅ Aguarda a inicialização
  }
  
  if (!isConnected) {
    return this.queryMock(sql, params);
  }
  // ... resto do código
}
```

### Ações Manuais

1. ✅ **Reativado categoria "Medicamentos"** no banco de dados
   ```sql
   UPDATE categories SET active = 1 WHERE name = 'Medicamentos'
   ```

## 🧪 Testes Realizados

✅ Verificação de autenticação nas rotas de categorias  
✅ Conexão MySQL estável (sem race condition)  
✅ Categorias carregadas corretamente do banco (não do mock)  
✅ Duplicatas verificadas apenas em categorias ativas  
✅ Categoria "Medicamentos" reativada e visível  

## 🎯 Resultado Final

Agora você pode:
- ✅ Ver categorias cadastradas (incluindo "Medicamentos")
- ✅ Criar categorias sem erro 409
- ✅ Editar categorias com sucesso
- ✅ Deletar categorias (soft delete) sem conflitos
- ✅ Recriar categorias deletadas com mesmo nome

---
**Data**: 22 de janeiro de 2026  
**Status**: ✅ CONCLUÍDO E TESTADO
