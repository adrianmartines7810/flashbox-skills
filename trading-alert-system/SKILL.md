---
name: trading-alert-system
description: Specialized knowledge for building real-time trading alert systems with multi-provider market data, strategy engines, and notification systems. Use when designing or implementing cryptocurrency, forex, or stock trading platforms with real-time alerts.
---

# Sistema de Alertas de Trading

Este skill proporciona conocimientos especializados para construir plataformas SaaS de alertas de trading en tiempo real, basado en la arquitectura diseñada para soportar múltiples mercados, proveedores de datos y estrategias de trading.

## Arquitectura de Referencia

### Componentes Principales
1. **Market Data Service** - Adaptadores agnósticos para proveedores (Binance, Bybit, Alpaca, Polygon, TwelveData, Finnhub)
2. **Strategy Engine Service** - Motor de reglas configurables con indicadores técnicos (RSI, MACD, EMA, SMA, Bollinger Bands, etc.)
3. **Alert Service** - Sistema de notificaciones multi-canal (Push, Telegram, Discord, Email, Web)
4. **User Service** - Autenticación, gestión de suscripciones y perfiles
5. **Dashboard Service** - Watchlists, historial de alertas y configuración
6. **AI Service** - Integración agnóstica con LLMs (Gemini, OpenAI, DeepSeek, Groq, OpenRouter)

### Patrones de Diseño Clave
- **Patron Adapter** para proveedores de datos agnósticos
- **Event-Driven Architecture** con Apache Kafka como columna vertebral
- **Motor de Estrategias basado en expresiones** configurables
- **Multi-tenancy** con isolación a nivel de esquema o tenantID
- **Cache multi-nivel** (L1 memoria local, L2 Redis, L3 CDN)
- **Circuit Breaker y Bulkhead** para resiliencia
- **Idempotencia** en todos los eventos para reintentos seguros

## Implementación del Motor de Estrategias

### Indicadores Técnicos Básicos
```javascript
// SMA (Simple Moving Average)
function calculateSMA(prices, period) {
  if (prices.length < period) return null;
  const sum = prices.slice(-period).reduce((a, b) => a + b, 0);
  return sum / period;
}

// EMA (Exponential Moving Average)
function calculateEMA(prices, period, previousEMA) {
  if (!previousEMA) return calculateSMA(prices, period);
  const multiplier = 2 / (period + 1);
  return (prices[prices.length - 1] - previousEMA) * multiplier + previousEMA;
}

// RSI (Relative Strength Index)
function calculateRSI(prices, period = 14) {
  if (prices.length < period + 1) return null;
  
  let gains = 0;
  let losses = 0;
  
  for (let i = 1; i <= period; i++) {
    const change = prices[prices.length - i] - prices[prices.length - i - 1];
    if (change >= 0) gains += change;
    else losses -= change;
  }
  
  let avgGain = gains / period;
  let avgLoss = losses / period;
  
  if (avgLoss === 0) return 100;
  
  const rs = avgGain / avgLoss;
  return 100 - (100 / (1 + rs));
}
```

### Motor de Expresión Seguro
Implementar un parser de expresiones que evite `eval()` y use AST walking para seguridad:
- Soporte para operadores: `>`, `<`, `>=`, `<=`, `==`, `!=`, `AND`, `OR`, `NOT`
- Funciones: `RSI(period)`, `EMA(period)`, `SMA(period)`, `CLOSE()`, `OPEN()`, `HIGH()`, `LOW()`, `VOLUME()`
- Validación de seguridad (prohibición de bucles, asignaciones, llamadas arbitrarias)

## Configuración de Proveedores de Datos

### Estructura de Adaptador
Cada proveedor debe implementar esta interfaz:
```javascript
class MarketDataAdapter {
  constructor(apiKey, apiSecret) {
    // Inicialización específica del proveedor
  }
  
  // Conectar WebSocket
  connect(symbols, callback) {
    // Implementación específica
  }
  
  // Desconectar
  disconnect() {
    // Implementación específica
  }
  
  // Obtener datos históricos (para backtesting)
  getHistoricalData(symbol, timeframe, limit) {
    // Implementación específica
  }
  
  // Normalizar datos al formato interno
  normalizeData(rawData) {
    // Convertir a formato común: { symbol, timestamp, open, high, low, close, volume }
  }
}
```

### Proveedores Soportados
- **Binance**: Criptomonedas (WebSocket: wss://stream.binance.com:9443/ws/)
- **Bybit**: Criptomonedas y derivados
- **Alpaca**: Acciones estadounidenses (sin comisiones)
- **Polygon**: Datos de mercado múltiple (acciones, forex, crypto)
- **TwelveData**: API unificada para múltiples instrumentos
- **Finnhub**: Datos en tiempo real y fundamentales

## Sistema de Notificaciones

### Canales de Alerta
1. **Push Notifications** (FCM para Android, APNS para iOS)
2. **Telegram** (Bot API)
3. **Discord** (Webhooks)
4. **Email** (SendGrid, SES o similar)
5. **Web Notifications** (In-app, Socket.io o similares)

### Plantillas de Mensaje
```javascript
const alertTemplates = {
  email: {
    subject: "🚨 Trading Alert: {{strategyName}} on {{symbol}}",
    body: """
    Estrategia: {{strategyName}}
    Símbolo: {{symbol}}
    Acción: {{action}} ({{direction}})
    Precio: {{price}}
    Tiempo: {{timestamp}}
    
    Detalles:
    {{details}}
    
    --- 
    Esta es una alerta automática. No constituye consejo de inversión.
    """
  },
  telegram: "🚨 *{{strategyName}}* en *{{symbol}}*\nAcción: {{action}} ({{direction}})\nPrecio: {{price}}\nTime: {{timestamp}}\n\n_{{details}}_",
  // ... otros canales
};
```

## Configuración de Base de Datos

### Esquema PostgreSQL Principal
```sql
-- Tenants (para multi-tenancy futuro)
CREATE TABLE tenants (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Usuarios
CREATE TABLE users (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  provider VARCHAR(50), -- google, apple, email
  provider_id VARCHAR(255),
  is_premium BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Watchlists
CREATE TABLE watchlists (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  symbols TEXT[] NOT NULL, -- Array de símbolos
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Estrategias
CREATE TABLE strategies (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  expression TEXT NOT NULL, -- Expresión de estrategia
  timeframe VARCHAR(10) NOT NULL, -- 1m, 5m, 15m, 1h, etc.
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Configuración de estrategia por usuario/símbolo
CREATE TABLE user_strategy_configs (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  strategy_id UUID REFERENCES strategies(id),
  symbol VARCHAR(20) NOT NULL,
  parameters JSONB, -- Parámetros específicos de la estrategia
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Historial de alertas
CREATE TABLE alerts (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  strategy_id UUID REFERENCES strategies(id),
  symbol VARCHAR(20) NOT NULL,
  action VARCHAR(10) NOT NULL, -- BUY, SELL
  direction VARCHAR(4) NOT NULL, -- LONG, SHORT
  price DECIMAL(20, 8) NOT NULL,
  timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Market data (usando TimescaleDB extension)
SELECT create_hypertable('market_data', 'timestamp');
CREATE TABLE market_data (
  time TIMESTAMP WITH TIME ZONE NOT NULL,
  symbol VARCHAR(20) NOT NULL,
  open DECIMAL(20, 8),
  high DECIMAL(20, 8),
  low DECIMAL(20, 8),
  close DECIMAL(20, 8),
  volume DECIMAL(20, 8),
  -- Indicadores calculados (opcional, para evitar recálculo)
  rsi_14 DECIMAL(5, 2),
  macd DECIMAL(20, 8),
  macd_signal DECIMAL(20, 8),
  macd_hist DECIMAL(20, 8),
  ema_20 DECIMAL(20, 8),
  ema_50 DECIMAL(20, 8),
  bb_upper DECIMAL(20, 8),
  bb_middle DECIMAL(20, 8),
  bb_lower DECIMAL(20, 8)
);

-- Índices para rendimiento
CREATE INDEX idx_market_data_symbol_time ON market_data(symbol, time DESC);
```

## Configuración de Kafka (Eventos)

### Topics Principales
1. `market-data.raw` - Datos OHLCV crudos de proveedores
2. `market-data.processed` - Datos normalizados + indicadores
3. `strategy.signals` - Señales generadas por estrategias
4. `alerts.generated` - Alertas listas para entrega
5. `alerts.delivered` - Resultados de entrega por canal
6. `user.events` - Eventos de usuario (login, cambios de suscripción)
7. `ai.requests` / `ai.responses` - Interacciones con LLMs

### Configuración de Particiones
- `market-data.processed`: Particiones por símbolo (ej: 1000 símbolos/partition)
- `strategy.signals`: Particiones por strategy_id
- `alerts.generated`: Particiones por tenant_id
- Factor de replicación: 3 para tolerancia a fallos

## Consideraciones de Rendimiento y Escalabilidad

### Estrategias de Optimización
1. **Procesamiento Incremental** de indicadores (solo actualizar nuevo tick)
2. **Buffers Circulares** para ventanas de tiempo (evitar realocaciones)
3. **Agrupación por Símbolo** - Todas las estrategias para un símbolo usan los mismos datos
4. **Caching Multi-nivel**:
   - L1: Memoria de proceso (datos más recientes)
   - L2: Redis (datos recientes, TTL 1-5 segundos)
   - L3: CDN para assets estáticos
5. **Lecturas de Réplica** para consultas no críticas (dashboard, reportes)
6. **Procesamiento por Lotes** donde la consistencia inmediata no sea requerida
7. **Request Collapsing** - Combinar requests idénticos en ventana de tiempo

### Límites de Protección
- Rate limiting en API gateway (100 req/min free, 1000 req/min premium)
- Connection pooling para bases de datos y servicios externos
- Timeouts configurables por tipo de operación
- Queue depth monitoring y alertas
- Auto-scaling basado en longitud de colas (usando KEDA)

## Características de IA/ML

### Integración Agnóstica de LLMs
Adaptador para múltiples proveedores:
```javascript
class LLMAdapter {
  constructor(provider, apiKey) {
    this.provider = provider; // gemini, openai, deepseek, groq, openrouter
    this.apiKey = apiKey;
  }
  
  async generateSummary(watchlistData) {
    // Implementación específica por proveedor
  }
  
  async explainSignal(alert, marketContext) {
    // Explicar por qué se generó una señal específica
  }
  
  async contextualAnalysis(symbol, timeframes) {
    // Análisis de múltiples timeframes y contexto de mercado
  }
}
```

### Funciones de IA
1. **Resumen de Mercado** - Condiciones generales cada 15min por watchlist
2. **Explicación de Señal** - Por qué se generó esta alerta específica
3. **Análisis Contextual** - Tendencias de múltiples timeframes, volatilidad, eventos de noticias
4. **Filtros de Seguridad** - Evitar consejos de inversión no autorizados
5. **Cache Inteligente** - Basado en similitud de prompts para reducir costos

## Consideraciones de Seguridad y Cumplimiento

### Protección de Datos
- Encriptación AES-256 en reposo para datos sensibles
- TLS 1.3 para todas las comunicaciones
- Rotación automática de claves
- Almacenamiento seguro de credenciales (HashiCorp Vault o similares)

### Cumplimiento Regulatorio
- Términos de servicio claros: solo informativo, no asesoría de inversión
- Descargos de responsabilidad en todas las comunicaciones
- Filtros de seguridad en prompts de IA (prohibición de recomendaciones específicas)
- Derecho al olvido y portabilidad de datos (GDPR/CCPA)
- Auditoría de acceso a datos sensibles

### Seguridad de Aplicación
- Headers de seguridad (CSP, HSTS, X-Frame-Options, etc.)
- Escaneo automático de dependencias (dependabot, snyk)
- Pruebas de penetración regulares
- WAF (Web Application Firewall) con OWASP CRS
- Autenticación multifactor opcional
- Sesiones seguras con expiración y renovación de tokens

## Patrones de Implementación Recomendados

### Desarrollo y Despliegue
1. **Desarrollo Dirigido por Pruebas (TDD)**
   - Pruebas unitarias para indicadores técnicos
   - Pruebas de integración para adaptadores de proveedores
   - Pruebas de contrato para interfaces entre servicios
2. **Integración Continua/Despliegue Continuo (CI/CD)**
   - Pipeline: build → test → security scan → deploy to staging → approval → production
   - Blue/Green deployments con rollback automático
   - Canary releases para características de riesgo
3. **Monitoreo y Observabilidad**
   - Métricas: Latencia, throughput, error rates
   - Logs: Estructurados con niveles apropiados
   - Tracing: Distributed tracing con Jaeger o similar
   - Alertas: Basadas en SLOs y SLIs
4. **Documentación**
   - OpenAPI 3.0 para todas las APIs
   - Documentación de arquitectura (C4 model)
   - Guías de usuario y tutoriales
   - Runbooks de operación

## Próximos Pasos para la Implementación

### Fase Inicial (MVP)
1. Configurar repositorio con estructura monorepo o multi-repo
2. Implementar adaptadores básicos (Binance y Alpaca)
3. Crear motor de expresiones simple para indicadores individuales
4. Desarrollar frontend básico con login, watchlist y visualización de precios
5. Implementar servicio de notificaciones por email y web
6. Configurar autenticación JWT básica
7. Desplegar en entorno de staging con monitoreo básico

### Expansión (Beta)
1. Añadir más proveedores (Bybit, Polygon, TwelveData, Finnhub)
2. Implementar indicadores avanzados (Bollinger Bands, volumen spike, breakouts)
3. Desarrollar app móvil con React Native/Expo
4. Añadir notificaciones por Telegram y Discord
5. Implementar sistema de suscripciones con Stripe
6. Mejorar dashboard con historial y configuración
7. Introducir Kafka para procesamiento de eventos
8. Implementar OAuth 2.0 (Google, Apple)

### Producción (GA)
1. Añadir capacidades de IA (resúmenes, explicaciones, análisis contextual)
2. Implementar backtesting y optimización de estrategias
3. Mejorar motor de expresiones para estrategias compuestas
4. Implementar multi-tenancy completo con isolación de esquema
5. Optimizar rendimiento para latencia P95 < 1s
6. Implementar características de seguridad avanzadas (WAF, DDoS protection)
7. Crear planes de capacidad y procedimientos de recuperación de desastres
8. Lanzamiento público con monitoreo intensivo y soporte extendido

Este skill proporciona la base conocimientos necesaria para diseñar, desarrollar y desplegar una plataforma SaaS de alertas de trading en tiempo real siguiendo las mejores prácticas de arquitectura de software, seguridad y escalabilidad.