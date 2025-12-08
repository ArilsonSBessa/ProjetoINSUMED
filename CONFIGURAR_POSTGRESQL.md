# Configurar PostgreSQL no Render

## Problema Atual
Os dados não estão sendo salvos após edição porque o SQLite é resetado a cada deploy no Render.

## Solução: Usar PostgreSQL

### Passo 1: Criar Banco PostgreSQL no Render
1. Acesse https://dashboard.render.com
2. Clique em "New +" → "PostgreSQL"
3. Configure:
   - Name: `insumed-db`
   - Database: `insumed_db`
   - User: `insumed_user`
   - Region: Escolha a mesma região do seu web service
   - Plan: Free
4. Clique em "Create Database"
5. Aguarde a criação (pode levar alguns minutos)

### Passo 2: Copiar a URL do Banco
1. Na página do banco PostgreSQL criado, procure por "Internal Database URL"
2. Copie a URL completa (formato: `postgresql://user:password@host:port/database`)

### Passo 3: Configurar Variável de Ambiente no Web Service
1. Vá para o seu Web Service no Render
2. Clique em "Environment"
3. Adicione uma nova variável:
   - Key: `DATABASE_URL`
   - Value: Cole a URL copiada no Passo 2
4. Clique em "Save Changes"

### Passo 4: Instalar Dependência
Adicione ao requirements.txt (se ainda não tiver):
```
psycopg2-binary
dj-database-url
```

### Passo 5: Deploy
O Render fará deploy automático. Aguarde finalizar.

### Passo 6: Executar Migrações
No Render, vá em "Shell" e execute:
```bash
python manage.py migrate
```

### Passo 7: Criar Superusuário (Opcional)
```bash
python manage.py createsuperuser
```

## Verificação
Após esses passos:
- Os dados serão persistidos entre deploys
- Edições serão salvas permanentemente
- O banco não será resetado

## Observação Importante
O settings.py já está configurado para usar PostgreSQL quando a variável DATABASE_URL existir:
```python
if os.environ.get('DATABASE_URL'):
    import dj_database_url
    DATABASES = {
        'default': dj_database_url.parse(os.environ.get('DATABASE_URL'))
    }
```

Portanto, você só precisa seguir os passos acima!
