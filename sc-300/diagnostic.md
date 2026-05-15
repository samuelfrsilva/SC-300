# 🆚 Diagnóstico Inicial — SC-300 (Dia 0)

**Objetivo:** Calibrar seu nível em 30 minutos. Respostas honestas determinarão `study-plan-personalized.md`.

**Instruções:**
1. Responda todas as 25 questões
2. Não consulte documentação (auto-avaliação genuína)
3. Marque resposta correta e compare com gabarito
4. Calcule % por seção (veja tabela no final)
5. Salve resultado em `score_per_domain.txt`
6. Leve resultado para calibrar `study-plan.md`

**Tempo:** 25–30 min

---

## 📋 SEÇÃO 0: PRÉ-REQUISITOS (5 questões × 1 pt = 5 pts)

### Q0.1 — HTTP Status Codes

Qual HTTP status code indica que o cliente NÃO está autenticado (faltam credenciais válidas)?

a) 400 Bad Request  
b) **401 Unauthorized** ← CORRETO  
c) 403 Forbidden  
d) 404 Not Found  

**Explicação:** 401 = identidade não comprovada. 403 = identidade OK, mas sem permissão. [HTTP Status Codes (learn.microsoft.com)](https://learn.microsoft.com/en-us/dotnet/api/system.net.httpstatuscode)

---

### Q0.2 — JSON vs. YAML

Qual afirmação sobre JSON é VERDADEIRA?

a) Suporta comentários nativamente  
b) Usa indentação para estrutura (como Python)  
c) **Chaves devem estar entre aspas duplas** ← CORRETO  
d) Permite vírgula no final de arrays  

**Explicação:** JSON requer chaves entre `"..."`. YAML não. [JSON Spec (json.org)](https://www.json.org/)

---

### Q0.3 — OAuth 2.0 Conceito

No fluxo OAuth 2.0 Authorization Code, qual é o propósito de um **scope**?

a) Identificar o servidor que autentica  
b) **Definir permissões granulares da app sobre dados do usuário** ← CORRETO  
c) Criptografar comunicação entre cliente e servidor  
d) Validar identidade do usuário  

**Explicação:** Scopes (ex: `Mail.Read`, `Calendars.ReadWrite`) limitam o que a app pode fazer. [OAuth 2.0 Flows (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)

---

### Q0.4 — Git Básico

Qual comando Git envia commits locais para o repositório remoto?

a) `git pull origin main`  
b) `git fetch origin main`  
c) **`git push origin main`** ← CORRETO  
d) `git commit -m "msg"`  

**Explicação:** `push` envia (local→remoto). `pull` baixa (remoto→local). `fetch` verifica sem mesclar. [Git Basics (github.com/skills)](https://github.com/skills/introduction-to-github)

---

### Q0.5 — Azure Subscription vs. Resource Group

Qual afirmação sobre Azure SUBSCRIPTION é VERDADEIRA?

a) Cada Resource Group tem sua própria Subscription  
b) **Um account pode ter múltiplas Subscriptions (contatos de faturação separados)** ← CORRETO  
c) Subscription e Resource Group são sinônimos  
d) Subscriptions são criados dentro de Resource Groups  

**Explicação:** Subscription = contrato faturação. Resource Group = container lógico de recursos. Hierarquia: Account → Subscriptions → RGs → Recursos. [Azure Concepts (learn.microsoft.com)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/decision-guides/subscriptions/)

---

## 📋 SEÇÃO 1: Autenticação & Gerenciamento de Acesso (5 questões × 1 pt = 5 pts)

### Q1.1 — MFA vs. SSPR

Qual é a diferença entre **MFA** (Multifactor Authentication) e **SSPR** (Self-Service Password Reset)?

a) MFA autentica; SSPR autoriza  
b) **MFA requer 2+ fatores para login. SSPR permite usuário resetar própria senha** ← CORRETO  
c) SSPR é mais seguro que MFA  
d) Ambos são sinônimos  

**Explicação:** MFA = segurança de autenticação (algo que sabe + tem + é). SSPR = conveniência (usuário muda senha sem help desk). [MFA (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/authentication/multi-factor-authentication) | [SSPR (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-sspr-windows)

---

### Q1.2 — Autenticação Sem Senha

Qual é um exemplo de autenticação **SEM SENHA** suportada pelo Entra ID?

a) Código PIN  
b) **Windows Hello for Business (face/fingerprint)** ← CORRETO  
c) Autenticação de dois fatores  
d) Senha gerada aleatoriamente  

**Explicação:** Sem-senha = sem senha tradicional. Exemplos: Windows Hello, FIDO2 key, Authenticator app (notificação push). [Passwordless Sign-in (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passwordless)

---

### Q1.3 — PHS vs. PTA (Sincronização Entra)

Qual afirmação sobre **Password Hash Sync (PHS)** é VERDADEIRA?

a) Sincroniza senha em texto plano  
b) **Hash da senha sincroniza; Entra valida localmente sem AD local** ← CORRETO  
c) Requer PTA (Pass-Through Auth)  
d) Não suporta MFA  

**Explicação:** PHS = hash de senha sincroniza (seguro), Entra autentica. PTA = autenticação passa pelo AD local (real-time). [Hybrid Identity (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect-sync-whatis)

---

### Q1.4 — Microsoft Authenticator App

Qual é um método de MFA suportado pelo Microsoft Authenticator App?

a) Apenas SMS one-time code  
b) **Notificação push (aprovar/rejeitar no app)** ← CORRETO  
c) Somente biometria (sem notificação)  
d) Compatível com Outlook apenas  

**Explicação:** Authenticator oferece: notificação push, TOTP (temporal code), biometria. [Microsoft Authenticator (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-authenticator-app)

---

### Q1.5 — RBAC: Owner vs. Contributor vs. Reader

Qual role RBAC no Azure pode deletar um recurso MAS NÃO pode gerenciar acesso (RBAC assignments)?

a) Owner  
b) **Contributor** ← CORRETO  
c) Reader  
d) Guest  

**Explicação:** Owner = tudo (incluir RBAC). Contributor = criar/modificar/deletar (sem RBAC). Reader = ler só. [Azure RBAC (learn.microsoft.com)](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

---

## 📋 SEÇÃO 2: Conditional Access & Session Management (5 questões × 1 pt = 5 pts)

### Q2.1 — Conditional Access Policy Components

Uma Conditional Access policy contém 3 componentes principais. Qual NÃO é um deles?

a) Assignments (usuários, apps, riscos)  
b) Conditions (localização, device risk)  
c) **Encryption keys** ← CORRETO (não faz parte de CA policy)  
d) Access Controls (grant/session)  

**Explicação:** CA policy = Assignments + Conditions + Access Controls. Encriptação é separada. [Conditional Access Structure (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)

---

### Q2.2 — Risk-Based Conditional Access

Qual é o propósito do **Sign-In Risk Detection** em Conditional Access?

a) Detectar quando app está usando senhas fracas  
b) **Identificar login anômalo (localização incomum, impossível viagem, IP suspeito)** ← CORRETO  
c) Medir performance do servidor  
d) Auditoria de acesso bem-sucedido  

**Explicação:** Sign-In Risk = análise em tempo real de padrão incomum. User Risk = behavior histórico. [Risk Detections (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/risk-based-conditional-access)

---

### Q2.3 — Session Controls em CA

Qual é um exemplo de **Session Control** em Conditional Access?

a) Exigir MFA  
b) **Forçar re-autenticação após 1 hora (continuous access evaluation)** ← CORRETO  
c) Bloquear apps não conformes  
d) Resetar senha do usuário  

**Explicação:** Grant control = MFA, device compliance. Session control = duração sessão, comportamento contínuo. [Session Controls (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-session-lifetime)

---

### Q2.4 — Identity Protection & User Risk

Qual evento dispara **User Risk** no Identity Protection?

a) Um login bem-sucedido de localização conhecida  
b) **Vazamento de credenciais (detectado em dark web)** ← CORRETO  
c) Usuário usa autenticação sem senha  
d) Usuário está em grupo de "Admin"  

**Explicação:** User Risk = comportamento de longo prazo (credenciais vazadas, padrão anômalo). Sign-In Risk = sessão atual. [Identity Protection Risk (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/protection/overview-identity-protection)

---

### Q2.5 — Continuous Access Evaluation (CAE)

O que **Continuous Access Evaluation (CAE)** faz em uma sessão ativa?

a) Valida sessão apenas no login  
b) **Re-avalia contexto continuamente (risco, compliance, localização) e revoga acesso se mudança crítica** ← CORRETO  
c) Força logout a cada 5 minutos  
d) Encripta toda tráfego  

**Explicação:** CAE = monitoramento contínuo sem esperar token expirar. Revoga imediatamente se risco aumenta. [CAE (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)

---

## 📋 SEÇÃO 3: Workload Identities & Application Access (5 questões × 1 pt = 5 pts)

### Q3.1 — App Registration vs. Service Principal

Qual é a diferença entre **App Registration** e **Service Principal**?

a) São a mesma coisa  
b) **App Reg = definiçãoapp (blueprintazul). Service Principal = instância no tenant (ator executável)** ← CORRETO  
c) App Reg é para usuários; Service Principal é para máquinas  
d) Service Principal é descontinuado  

**Explicação:** App Reg = "template" (como classe em código). Service Principal = instância (como objeto em Runtime). [App Registration (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)

---

### Q3.2 — Managed Identity

Qual é a vantagem de usar **Managed Identity** em vez de Client Credentials (secrets)?

a) Managed Identity é mais rápida  
b) **Managed Identity elimina necessidade de gerenciar segredos (credenciais em código)** ← CORRETO  
c) Managed Identity funciona fora do Azure  
d) Secrets são obsoletos  

**Explicação:** Managed Identity = segurança nativa Azure (sem secrets em `.env` ou cofre). Recomendado para Azure resources (VMs, App Service, etc.). [Managed Identity (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)

---

### Q3.3 — Delegated vs. Application Permissions

Qual tipo de permissão é necessário para uma **app invocar Microsoft Graph API EM NOME PRÓPRIO (sem usuário logado)**?

a) Delegated Permissions  
b) **Application Permissions** ← CORRETO  
c) Ambas são necessárias  
d) Nenhuma; qualquer app pode acessar  

**Explicação:** Delegated = app age em nome do usuário logado. Application = app age como si mesma (ex: job scheduler). [Permissions (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview)

---

### Q3.4 — OAuth 2.0 Authorization Code vs. Client Credentials

Qual OAuth 2.0 flow é **MAIS APROPRIADO para uma API chamada server-to-server (sem user interativo)**?

a) Authorization Code  
b) **Client Credentials** ← CORRETO  
c) Implicit  
d) Resource Owner Password  

**Explicação:** Authorization Code = user presente (web app). Client Credentials = app-to-app (daemon). [OAuth Flows (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-cred-grant-flow)

---

### Q3.5 — Consent & Scopes

Quando um **admin** concede consentimento a uma app para acessar "Mail.Read" do tenant inteiro, que tipo de consentimento é?

a) User Consent (consentimento de usuário único)  
b) **Admin Consent (consentimento em nome de todos os usuários do tenant)** ← CORRETO  
c) Implicit Consent  
d) Revoked Consent  

**Explicação:** Admin Consent = app acessa dados de TODOS (ex: sincronizar calendários de toda empresa). User Consent = dados do user logado. [Consent Types (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview)

---

## 📋 SEÇÃO 4: Identity Governance & Monitoring (5 questões × 1 pt = 5 pts)

### Q4.1 — Entitlement Management

Qual é o propósito do **Entitlement Management** no Entra ID?

a) Auditar todos os logins históricos  
b) **Provisionar/desprovisionar acesso dinamicamente (auto-expirável, aprovações de catalog)** ← CORRETO  
c) Encriptar senhas de usuário  
d) Sincronizar AD local com Entra  

**Explicação:** Entitlement Mgmt = governança de acesso (quem tem acesso a quê, por quanto tempo, com aprovações). [Entitlement Management (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)

---

### Q4.2 — Access Reviews

Qual é um caso de uso de **Access Reviews** no Entra ID?

a) Bloquearconta comprometida  
b) **Auditar periodicamente quem tem acesso a recurso crítico (certificar atualidade)** ← CORRETO  
c) Enforçar MFA globalmente  
d) Sincronizar permissões  

**Explicação:** Access Review = certificação periódica ("sim, João ainda precisa de acesso?"). Remove acesso expirado/desnecessário. [Access Reviews (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)

---

### Q4.3 — Privileged Identity Management (PIM)

Qual é a principal função do **Privileged Identity Management (PIM)**?

a) Monitorar logins de todos usuários  
b) **Elevar roles privilegiadas (ex: Admin) temporariamente com aprovação + audit** ← CORRETO  
c) Sincronizar AD local  
d) Encriptar senhas  

**Explicação:** PIM = acesso privilegiado on-demand (ex: "Preciso de Admin por 2h" → aprovação → timeout automático). [PIM (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)

---

### Q4.4 — KQL & Log Analytics

Qual ferramenta você usaria para **consultar logs de auditoria Entra ID** com queries personalizadas?

a) Azure Portal UI (sem queries)  
b) **Kusto Query Language (KQL) em Log Analytics Workspace** ← CORRETO  
c) SQL Server Management Studio  
d) Excel  

**Explicação:** KQL = linguagem para analisar logs (Entra, Azure, apps). Log Analytics = backend. [KQL (learn.microsoft.com)](https://learn.microsoft.com/en-us/kusto/query/) | [Log Analytics (learn.microsoft.com)](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)

---

### Q4.5 — Identity Secure Score

O que é o **Identity Secure Score**?

a) Número de usuários no tenant  
b) **Métrica de postura de segurança Entra (% de ações recomendadas implementadas)** ← CORRETO  
c) Velocidade de autenticação  
d) Número de logins bem-sucedidos  

**Explicação:** Secure Score = dashboard mostrando: MFA coverage, CA policies, PIM adoption, etc. Score alto = postura forte. [Secure Score (learn.microsoft.com)](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/secure-score)

---

## 📊 Tabela de Auto-Correção

Marque respostas corretas (1 ponto cada):

| Seção | Questão | Sua Resposta | Correta? | Pontos |
|-------|---------|-------------|----------|--------|
| **PRÉ-REQ** | Q0.1 (HTTP 401) | ___ | b ✓ | ___ |
| | Q0.2 (JSON chaves) | ___ | c ✓ | ___ |
| | Q0.3 (OAuth Scopes) | ___ | b ✓ | ___ |
| | Q0.4 (Git push) | ___ | c ✓ | ___ |
| | Q0.5 (Azure Subscription) | ___ | b ✓ | ___ |
| **SEÇÃO 1** | Q1.1 (MFA vs. SSPR) | ___ | b ✓ | ___ |
| | Q1.2 (Passwordless) | ___ | b ✓ | ___ |
| | Q1.3 (PHS) | ___ | b ✓ | ___ |
| | Q1.4 (Authenticator) | ___ | b ✓ | ___ |
| | Q1.5 (RBAC Contributor) | ___ | b ✓ | ___ |
| **SEÇÃO 2** | Q2.1 (CA Components) | ___ | c ✓ | ___ |
| | Q2.2 (Sign-in Risk) | ___ | b ✓ | ___ |
| | Q2.3 (Session Control) | ___ | b ✓ | ___ |
| | Q2.4 (User Risk) | ___ | b ✓ | ___ |
| | Q2.5 (CAE) | ___ | b ✓ | ___ |
| **SEÇÃO 3** | Q3.1 (App Reg vs. SP) | ___ | b ✓ | ___ |
| | Q3.2 (Managed Identity) | ___ | b ✓ | ___ |
| | Q3.3 (App Permissions) | ___ | b ✓ | ___ |
| | Q3.4 (Client Credentials) | ___ | b ✓ | ___ |
| | Q3.5 (Admin Consent) | ___ | b ✓ | ___ |
| **SEÇÃO 4** | Q4.1 (Entitlement Mgmt) | ___ | b ✓ | ___ |
| | Q4.2 (Access Reviews) | ___ | b ✓ | ___ |
| | Q4.3 (PIM) | ___ | b ✓ | ___ |
| | Q4.4 (KQL) | ___ | b ✓ | ___ |
| | Q4.5 (Secure Score) | ___ | b ✓ | ___ |

---

## 📈 Cálculo de Score

Calcule seus pontos por seção:

```
PRÉ-REQUISITOS:      ___ / 5  = __% 
   └─ <30% → Complete fundamentals.md
   └─ 30-70% → Review blocos específicos
   └─ >70% → Pule fundamentals.md

DOMÍNIO 1 (Auth):    ___ / 5  = __% 
   └─ <40% → Estender 1.5–2× o tempo
   └─ 40-70% → Cobertura padrão
   └─ >70% → Comprimir 20%

DOMÍNIO 2 (CA):      ___ / 5  = __% (mesma lógica)

DOMÍNIO 3 (Workload ID): ___ / 5 = __% (mesma lógica)

DOMÍNIO 4 (Gov):     ___ / 5  = __% (mesma lógica)

TOTAL GERAL:         ___ / 25 = __% 
   └─ <40% → Estender cronograma 1–2 semanas
   └─ 40-70% → Cronograma padrão (43 dias)
   └─ >70% → Possível comprimir para 30 dias
```

---

## ✅ Próximos Passos

1. **Salve resultado:** Crie arquivo `score_per_domain.txt`
   ```
   PRÉ-REQUISITOS: 3/5 = 60%
   DOMÍNIO 1: 4/5 = 80%
   DOMÍNIO 2: 2/5 = 40%
   DOMÍNIO 3: 1/5 = 20%
   DOMÍNIO 4: 3/5 = 60%
   TOTAL: 13/25 = 52%
   ```

2. **Se PRÉ-REQ < 30%:** Estude `fundamentals.md` (~2–3h)

3. **Customize estudo:** Script gera `study-plan-personalized.md`
   ```bash
   python3 scripts/generate_study_plan.py --diagnostic score_per_domain.txt
   ```

4. **Comece Dia 1:** Siga seu cronograma personalizado

---

**Status:** ✅ Diagnóstico disponível  
**Tempo:** 25–30 min  
**Próximo:** Salve resultado e customize study-plan.md
