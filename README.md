# Análisis de Transferencias de Stablecoins en Ethereum (2017–2025)

## 🎯 Problema de Negocio
¿Quién sostiene realmente la liquidez de las principales stablecoins en Ethereum (**USDT**, **USDC** y **DAI**)? 

Analizamos más de **595 millones de transferencias** (86 GB en formato Parquet) para determinar si el ecosistema está impulsado por usuarios minoristas (*retail*) haciendo pagos cotidianos o por grandes capitales (*ballenas*), e identificar patrones de adopción y recurrencia.

---

## 🛠️ Herramientas y Metodología
* **SQL (DuckDB):** Procesamiento analítico directo sobre archivos Parquet particionados.
* **Python (Pandas & Matplotlib):** Manipulación de resultados y visualización de datos.
* **Limpieza de datos:** 
  * Se filtraron más de **21 millones de transferencias en `$0` o nulas** (spam y aprobaciones de contratos).
  * Se recalcularon los montos en USD directamente desde `amount_raw` aplicando los decimales oficiales de cada contrato ERC-20 (`10^6` para USDT/USDC y `10^18` para DAI).

---

## 📊 Hallazgos Principales

### 1. Volumen Total vs. Uso Cotidiano
* **USDT** lidera en cantidad de operaciones (**358.2M de transferencias**) con la mediana más baja (**$590 USD**), consolidándose como la moneda de uso masivo.
* **USDC** domina en volumen total movido (**$20.43 billones USD**) con casi la mitad de transacciones que USDT, impulsado por operaciones de mayor ticket.
* **DAI** concentra operaciones de alto valor (**$10.64 billones USD** en 24.9M de transferencias), con un promedio de **$427,302 USD**.

![Volumen por Moneda](01_volumen_monedas.png)

### 2. Concentración de Capital: Ballenas vs. Retail
Existe una fuerte asimetría en la distribución del capital (efecto Pareto):
* **Retail (< $1,000):** Representan el **55.55%** de las transferencias, pero apenas mueven el **0.17%** del dinero total.
* **Medianos ($1,000 - $100,000):** Aportan el **39.88%** de las operaciones y el **6.39%** del volumen.
* **Ballenas (> $100,000):** Con solo el **4.57%** de las transacciones, concentran el **93.44%** de toda la liquidez (**$41.38 billones USD**).

![Ballenas vs Retail](02_ballenas_vs_retail.png)

### 3. Adopción y Actores Institucionales (2025)
* **USDT** alcanza **10.62 millones** de billeteras activas únicas en 2025 (8.06 tx/billetera), frente a **6.38 millones** en USDC (11.70 tx/billetera) y **281 mil** en DAI (13.24 tx/billetera).
* El análisis del **Top 5 de emisores institucionales** confirma que la liquidez está dominada por infraestructura financiera on-chain: protocolos de préstamos DeFi (**Morpho Blue**, $1.43B), emisiones de tesorería (*minting*, $789B) y exchanges centralizados (**Coinbase**, $398B).

![Billeteras Activas 2025](03_billeteras_2025.png)

---

## 💡 Conclusiones
1. **Doble ecosistema:** Los usuarios minoristas sostienen la actividad transaccional de la red, pero la liquidez financiera depende casi por completo de actores institucionales.
2. **Especialización por activo:** USDT funciona como riel de pagos masivo, USDC como vehículo institucional y DAI como moneda especializada para protocolos DeFi.

---
📂 **Código completo y consultas SQL:** Ver [Notebook de Análisis](01_analisis_stablecoins.ipynb)
