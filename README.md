<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=2600&pause=900&color=8A7FFF&center=true&vCenter=true&width=820&lines=Contract_AR;Contratos+inteligentes+%C2%B7+Web3+%2F+LegalTech;Firma+digital+%2B+Polygon+%2B+IPFS" alt="Typing SVG" />

<a href="https://github.com/estebanghinamo"><img src="https://img.shields.io/badge/⬅_Perfil-181717?style=for-the-badge&logo=github&logoColor=white" alt="Perfil"/></a>

</div>

---

### ⚖️ Sobre el proyecto

**Contract_AR** es una plataforma digital que fusiona el ámbito legal con la tecnología blockchain descentralizada. Permite la generación, firma electrónica y almacenamiento de contratos inteligentes utilizando la red **Polygon** e **IPFS**, garantizando la integridad, inmutabilidad y autenticidad de los documentos sin necesidad de intermediarios (como escribanos o notarios).

- 🔏 **Firmas digitales descentralizadas**: integración nativa con wallets Web3 (MetaMask, TrustWallet) para firmar contratos mediante validación de clave privada.
- 🗄️ **Almacenamiento inmutable (IPFS)**: los contratos se suben a IPFS generando un hash único que asegura que el documento no pueda alterarse tras su firma.
- 💳 **Pasarela de pagos**: integración con la API de Mercado Pago (modelo pay-per-contract).
- 📜 **Validez legal (Argentina)**: arquitectura pensada para la Ley 25.506 de Firma Digital, el Código Civil y Comercial para contratos electrónicos, y la Ley 25.326 de Protección de Datos.
- 🗂️ **Gestión documental completa**: trazabilidad por UUID único, historial de firmas y exportación a PDF.

---

### 🛠️ Stack

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Polygon](https://img.shields.io/badge/Polygon-8247E5?style=for-the-badge&logo=polygon&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS-65C2CB?style=for-the-badge&logo=ipfs&logoColor=white)

</div>

Arquitectura híbrida off-chain / on-chain: **React** en el frontend, **Node.js + Express** en el backend, **PostgreSQL** para perfiles y metadatos (off-chain), y **Polygon + IPFS** para firma y almacenamiento inmutable (on-chain). Autenticación con wallets compatibles con EVM.

---

### 🚀 Flujo de uso

1. **Creación**: el proveedor se autentica, sube/redacta el contrato y abona el arancel vía Mercado Pago.
2. **Despliegue**: el documento se consolida en IPFS, obteniendo su hash inmutable.
3. **Firma del proveedor**: primera firma digital interactuando con su wallet.
4. **Firma del consumidor**: la contraparte recibe la notificación, verifica la integridad del contrato mediante el hash y firma digitalmente para cerrar el acuerdo.

---

<div align="center"><sub>Córdoba, Argentina 🇦🇷</sub></div>
