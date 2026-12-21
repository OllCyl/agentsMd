# Frontend-Demo - Statisk Frontend Utan Backend

---
**version:** 1.0.0
**typ:** Valbar (Opt-in)
**status:** Aktiveras explicit när frontend-demo krävs
**aktiveringskriterier:** Demo av flöden innan backend finns, prototyp, konceptvalidering
---

## 🎯 SYFTE OCH TILLÄMPNINGSOMRÅDE

Denna metod används för att skapa en **statisk frontend** som kan hostas och demonstreras **utan en riktig backend**.

**Typiska situationer:**
- Demo av användarflöden innan backend finns
- Prototyp- eller konceptvalidering
- En testbar frontend som kan köras standalone

**Viktigt:** Denna struktur är **valbar** och behöver **inte** användas. Använd endast när du bygger en statisk frontend-demo.

---

## 🏗️ GRUNDPRINCIPER

- Applikationen är **en statisk frontend** - ingen serverlogik
- All extern data kommer från **mockdata** bakom servicegränsen
- **Komponenter ska INTE kunna avgöra** om data kommer från mock, API eller WebSocket
- Övergång från mock till riktig data sker genom att **byta serviceimplementation**, inte genom att ändra komponenter

---

## 📊 DATAFLÖDE

```
Component
    ↓
hook / context
    ↓
service interface
    ↓
mockdata
```

---

## 📁 STRUKTUR

### Mockdata

Mockdata placeras i `data/`-katalogen:

```
data/
├── products.json
├── users.json
└── ...
```

### Services

Services ansvarar för:
- Kommunikation med extern datakälla
- Eventuell normalisering vid systemgränsen
- **Abstraherar** datakällan (mock, API, WebSocket)

**Princip:** Om samma tjänst senare ska prata med ett riktigt API byts **endast serviceimplementationen** - inte komponenterna.

---

## 🚀 DEPLOYMENT

### Byggprocess

Frontend byggs som en statisk applikation och distribueras som **Docker image** (primär deploymentartefakt).

**Multi-stage build:**

```dockerfile
# Stage 1: Node
FROM node:alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: nginx-unprivileged
FROM nginx:alpine
COPY --from=0 /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Produktionskonfiguration

- **Node.js och build dependencies** finns **INTE** i produktionsimagen
- **nginx** hanterar SPA-fallback: alla routes returnerar `index.html` så att React Router kan hantera klientrouting
- **Build-konfiguration** anges via `VITE_*`-variabler (eller motsvarande)
- **Runtime-konfiguration** införs först när samma image ska konfigureras olika per miljö

> **Varning:** `VITE_*`-variabler är **publika** och får **ALDRIG** innehålla secrets.

---

## ⚠️ AVGRÄNSNINGAR

Detta är en **demo-applikation**, vilket innebär:

- ❌ **Ingen auktoritativ serverstate** - Staten hanteras lokal i frontend
- ❌ **Ingen riktig autentisering** - Autentisering kan endast simuleras
- ❌ **Ingen behörighetskontroll** - All data är tillgänglig för alla "användare"
- ❌ **Ingen delad state** - State som måste delas mellan användare kan **INTE** realiseras

---

## 🔄 ÖVERGÅNG TILL RIKTIG BACKEND

Om demon senare ska få en riktig backend:

1. **Klienten** skickar intentioner via serviceskiktet
2. **Servern** blir auktoritativ för state
3. **Serviceskiktet** byter datakälla från mock till riktig backend
4. **Backend-arkitektur** och dess konventioner beskrivs separat

> **Viktigt:** Övergången sker **genom att byta implementation bakom servicegränsen** - komponenter förblir oförändrade.

---

## 💡 AKTIVERING

För att aktivera frontend-demo struktur i ett projekt:

1. **Lägg till** i projektspecifik AGENTS.md:
   ```markdown
   ## Frontend-Demo Struktur
   
   Detta projekt använd **frontend-demo struktur**.
   
   - Följ `workflows/frontend-demo.md`
   - Mockdata finns i `data/`
   ```

---

*Se `rules/core-behavior.md` för vägledande principer.*
*Se `rules/code-conventions.md` för kodstruktur.*
