# Awesome-Public-Key-Infrastructure-PKI

![Awesome PKI Banner](./assets/banner.svg)

## Top Public Key Infrastructure (PKI) Ecosystem 🔐

[![Awesome](https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Curated](https://img.shields.io/badge/Curated-List-58a6ff?style=flat-square)](https://github.com/ishandutta2007/Awesome-Public-Key-Infrastructure-PKI)
[![Open Source First](https://img.shields.io/badge/Open%20Source-First-f78166?style=flat-square)](https://github.com/ishandutta2007/Awesome-Public-Key-Infrastructure-PKI)
[![Updated](https://img.shields.io/badge/Updated-Dec%202026-3fb950?style=flat-square)](https://github.com/ishandutta2007/Awesome-Public-Key-Infrastructure-PKI)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub followers](https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=social)](https://github.com/ishandutta2007)

---

**Curated List of SaaS Products & Open-Source GitHub Projects**  📋  
*Focused on Certificate Authorities, Certificate Lifecycle Management & Self-Hosted PKI*  🎯  

**Last updated: December 2026** 📅

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Public Key Infrastructure (PKI)**. These tools issue, manage, and revoke digital certificates—the trust anchors behind HTTPS, mutual TLS, code signing, and device identity. The category spans public CAs (DigiCert, Let's Encrypt, Cloudflare's forthcoming CA), enterprise certificate lifecycle management (CLM) platforms (Venafi, Keyfactor), and self-hosted PKI software (step-ca, EJBCA). 🔑

### Sector Overview & Market Dynamics 📊

The **PKI & Certificate Lifecycle Management market** is estimated at **$4.2B–$5.1B (2024)**, projected to reach **$12B+ by 2030** (CAGR ~18–20%), driven by shrinking certificate validity (47-day standard), zero-trust adoption, post-quantum migration, and IoT/device identity explosion. 📈 The sector is **moderately concentrated**: the **public CA tier** is an oligopoly (DigiCert, Sectigo, GlobalSign, Entrust control ~85% of OV/EV issuance), while the **enterprise CLM tier** has two clear leaders (Venafi/CyberArk, Keyfactor) but a long tail of niche players. The **self-hosted PKI tier** is **highly fragmented** with 10+ viable open-source CAs (step-ca, EJBCA, Dogtag, OpenXPKI, CFSSL, Boulder, XiPKI, OpenCA, Smallstep, Vault PKI) and no single dominant project. 🏢

---

## SaaS/Hosted Platforms 🏢

| Product | Category | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|---------|----------|------------------------|-------------------|----------------------------------|-------------|
| **[Venafi (CyberArk)](https://www.venafi.com/)** | Enterprise CLM | **$50,000+/year** (Trust Protection Platform, ~5,000 certs) | **30-day free trial** (full platform, up to 1,000 certs) | **$1.6B+ revenue** (CyberArk FY2024); acquired for **$1.54B** (2023) | Enterprise machine identity management platform. Provides discovery, policy-driven lifecycle management, and provisioning for certificates and private keys across network devices, applications, and cloud environments. The benchmark for enterprise CLM scale and governance. 🏆 |
| **[Keyfactor](https://www.keyfactor.com/)** | Enterprise CLM | **$75,000+/year** (Command platform, ~10,000 certs) | **30-day free trial** (full platform, discovery + 500 certs) | **$200M+ ARR** (2024); **$1.3B valuation** (2022 Series C) | Trust control plane for cryptographic identities. Combines discovery (cloud, on-prem, endpoints, code repos), risk analysis (expired assets, weak crypto, quantum risk), provisioning (modern PKI, code signing), orchestration (automated renewal/rotation), and governance (policy enforcement, RBAC). Customers report 10× reduction in signing costs and 80% decrease in key ceremony costs. 🔐 |
| **[DigiCert](https://www.digicert.com/)** | Public CA + CLM | **$372/year** (Basic OV, 1 domain); **$540/year** (EV, 1 domain) | **30-day free trial** (CertCentral platform, 5 certs); **No free certificates** | **$500M+ revenue** (2024 est.); **$3.5B+ valuation** (private) | Enterprise CA with the widest range of TLS/SSL certificate types (OV, EV, wildcard, multi-domain). DigiCert CertCentral is a widely deployed certificate lifecycle management platform. 97% of the world's largest banks trust DigiCert EV/OV certificates. Offers post-quantum sandbox and eIDAS-qualified certificates. 🏦 |
| **[Sectigo](https://sectigo.com/)** | Public CA + CLM | **$410/year** (Multi-domain DV); **$690/year** (OV); **$900/year** (EV) | **90-day free trial** (Sectigo Certificate Manager, 20 certs); **No free certificates** | **$300M+ revenue** (2024 est.); **$1.2B+ valuation** (private) | Commercial CA with multi-domain DV, OV, and EV certificates. Notes that certificate validity periods are shrinking toward a **47-day standard**, making multi-year subscriptions a cost-management strategy. 📉 |
| **[AWS Private CA](https://aws.amazon.com/privateca/)** | Managed Private CA | **$400/month** ($4,800/year) per CA hierarchy + **$0.75/cert** (first 1,000) | **AWS Free Tier**: **1 CA hierarchy free for 12 months** (up to 50,000 certs/month) | **Part of AWS** ($100B+ annual revenue); standalone valuation not disclosed | Managed private certificate authority service for internal PKI. Supports RSA, ECDSA, and **ML-DSA (post-quantum)** algorithms. Issues X.509 certificates for TLS, user/device authentication, code signing, and OCSP. Regional resource; integrates with ACM for certificate deployment to AWS services. ☁️ |
| **[GlobalSign](https://www.globalsign.com/)** | Public CA | **~$420–560/year** (OV, 1 domain); EV higher | **30-day free trial** (GCC platform, 5 certs); **No free certificates** | **$200M+ revenue** (2024 est.); part of GMO Internet Group (¥500B+ market cap) | Commercial CA with DV, OV, EV, multi-domain, and wildcard certificates. OV certificates typically **¥3,000–4,000/year** (~$420–560) for one year; OV/EV validation can complete in 1–3 business days. Positions OV as the enterprise default (58% of enterprise deployments) and EV for financial/government use. 🌐 |
| **[Entrust](https://www.entrust.com/)** | Public CA + CLM | **$199/year** (Standard Plus OV, 1 domain, up to 250 SANs) | **30-day free trial** (Entrust Certificate Services, 10 certs); **No free certificates** | **$500M+ revenue** (2024 est.); private | Commercial CA with Standard Plus OV certificates at **$199/year** for one domain, with additional domains available up to 250 per certificate. Unlimited reissues and server licenses included. Entrust Certificate Services platform provides lifecycle management. 🔒 |
| **[Let's Encrypt](https://letsencrypt.org/)** | Public CA (Free) | **$0** (completely free) | **Forever free** — unlimited certificates, 90-day validity, auto-renewal via ACME | **Non-profit** (ISRG); **$5M–10M annual budget** (donations/sponsors) | Free, automated, open-to-anyone public CA using the ACME protocol. Issuance requires domain validation via DNS record or HTTP resource, then a signed CSR. Certificates are logged to Certificate Transparency. The benchmark for automated, browser-trusted TLS at zero cost. Post-quantum certificates planned for 2027. 🆓 |
| **[Cloudflare Certificate Authority](https://blog.cloudflare.com/)** | Public CA (Upcoming) | **$0** planned for standard MTC issuance (classical TBD) | **Not yet available** — targeted Q1 2027 production pending root program approval | **Part of Cloudflare** ($1.3B+ ARR 2024); **$20B+ valuation** | Announced September 2026: Cloudflare is becoming a public CA, issuing both classical TLS certificates and **post-quantum Merkle Tree Certificates (MTCs)**. Standard MTC issuance planned to be **free**. MTCs make Certificate Transparency structural—a certificate cannot exist outside the published Merkle tree. Cloudflare's ACME infrastructure is forked from Let's Encrypt's Boulder software. **Caveat**: Not yet generally available; classical CA services forthcoming. ☁️🔮 |

> **Legend**: CLM = Certificate Lifecycle Management; OV = Organization Validated; EV = Extended Validation; DV = Domain Validated; SAN = Subject Alternative Name; MTC = Merkle Tree Certificate; ACME = Automated Certificate Management Environment.

---

## Open-Source GitHub Projects 🌟

Sorted by GitHub_Stars (descending). Each badge links to the project's stargazers page.

| Project | GitHub_Stars | License | Description |
|---------|-------|---------|-------------|
| **[CFSSL (Cloudflare)](https://github.com/cloudflare/cfssl)** | [![Stars](https://img.shields.io/github/stars/cloudflare/cfssl?style=social&color=white)](https://github.com/cloudflare/cfssl/stargazers) | BSD-2-Clause | Cloudflare's PKI/TLS toolkit for certificate signing, verification, and bundling. Lighter than step-ca or EJBCA; useful as a signing library rather than a full CA platform. ⚡ |
| **[step-ca (Smallstep)](https://github.com/smallstep/certificates)** | [![Stars](https://img.shields.io/github/stars/smallstep/certificates?style=social&color=white)](https://github.com/smallstep/certificates/stargazers) | Apache 2.0 | Modern, open-source online certificate authority designed for **automated certificate management**. Provides a lightweight, horizontally scalable CA with ACME support, automated renewal via the step CLI and Go SDK, SSH certificate issuance, and single-command certificate generation (`step ca certificate`). Ranked #2 in independent 2026 PKI software comparisons (7.5/10). **Best for**: internal PKI, zero-trust mTLS, and teams wanting automated certificate lifecycle without enterprise CLM overhead. 🚀 |
| **[Boulder](https://github.com/letsencrypt/boulder)** | [![Stars](https://img.shields.io/github/stars/letsencrypt/boulder?style=social&color=white)](https://github.com/letsencrypt/boulder/stargazers) | MPL 2.0 | Let's Encrypt's ACME CA implementation, the software behind the public CA. Cloudflare forked Boulder for its forthcoming CA. Self-hosting Boulder is non-trivial and primarily of interest to CA operators, not internal PKI users. 🏗️ |
| **[EJBCA (Keyfactor Community)](https://github.com/Keyfactor/ejbca-ce)** | [![Stars](https://img.shields.io/github/stars/Keyfactor/ejbca-ce?style=social&color=white)](https://github.com/Keyfactor/ejbca-ce/stargazers) | LGPL | Enterprise-grade open-source certificate authority for Linux, Windows, macOS, and web. Ranked **#1 in independent 2026 PKI software comparisons** (7.6/10). Supports complex PKI hierarchies (root, intermediate, sub-CAs), multiple enrollment protocols (ACME, SCEP, EST, CMP), HSM integration, certificate profiles, and high-availability deployments. **Best for**: organizations needing a full-featured, production-grade CA with enterprise protocol support and the option to scale to large certificate volumes. 🏢 |
| **[OpenXPKI](https://github.com/openxpki/openxpki)** | [![Stars](https://img.shields.io/github/stars/openxpki/openxpki?style=social&color=white)](https://github.com/openxpki/openxpki/stargazers) | Apache 2.0 | Open-source PKI software for Linux and web, focused on **customizable X.509v3 certificate workflows** and enrollment. Ranked #10 in independent 2026 comparisons (5.7/10). **Best for**: teams needing workflow-driven certificate issuance with custom enrollment logic. ⚙️ |
| **[XiPKI](https://github.com/xipki/xipki)** | [![Stars](https://img.shields.io/github/stars/xipki/xipki?style=social&color=white)](https://github.com/xipki/xipki/stargazers) | Apache 2.0 | Open-source PKI for Linux and macOS providing CA, RA, and OCSP functions with certificate protocol support. Ranked #12 in 2026 comparisons (5.7/10). 🔧 |
| **[Dogtag Certificate System](https://github.com/dogtagpki/pki)** | [![Stars](https://img.shields.io/github/stars/dogtagpki/pki?style=social&color=white)](https://github.com/dogtagpki/pki/stargazers) | GPL | Enterprise-class open-source certificate authority for deploying PKI at scale. Originally developed by Red Hat for Fedora and Red Hat Enterprise Linux certificate management. Supports CA, KRA (key recovery authority), OCSP, and TKS (token key service) subsystems. **Best for**: large-scale PKI deployments in Red Hat-centric environments. 🎩 |
| **[OpenCA PKI](https://github.com/openca/openca-base)** | [![Stars](https://img.shields.io/github/stars/openca/openca-base?style=social&color=white)](https://github.com/openca/openca-base/stargazers) | Custom | Open-source certificate authority for Linux, Windows, macOS, and web. Sets up and manages a complete PKI including CA, RA (registration authority), and OCSP responder. Ranked #6 in independent 2026 comparisons (5.9/10). **Best for**: organizations wanting a traditional PKI hierarchy with RA workflows. 📜 |

### Additional Strong Open-Source Options ➕

| Project | GitHub_Stars | License | Description |
|---------|-------|---------|-------------|
| **[Vault PKI (HashiCorp)](https://github.com/hashicorp/vault)** | [![Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers) | BSL-1.0 | HashiCorp Vault's built-in PKI secrets engine. Issues dynamic X.509 certificates with TTL-based lease, supports root/intermediate CAs, ACME, and CRL/OCSP. Excellent for teams already using Vault for secrets management. 🔐 |
| **[Smallstep CLI](https://github.com/smallstep/cli)** | [![Stars](https://img.shields.io/github/stars/smallstep/cli?style=social&color=white)](https://github.com/smallstep/cli/stargazers) | Apache 2.0 | Command-line companion to step-ca for certificate lifecycle management (issuance, renewal, revocation, SSH certificates, ACME client). The primary interface for operating step-ca in production. 💻 |
| **[cert-manager](https://github.com/cert-manager/cert-manager)** | [![Stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers) | Apache 2.0 | Kubernetes-native certificate management controller. Automates issuance and renewal from Let's Encrypt, Venafi, self-signed, or any ACME/CA. The de facto standard for TLS in Kubernetes. ☸️ |
| **[mkcert](https://github.com/FiloSottile/mkcert)** | [![Stars](https://img.shields.io/github/stars/FiloSottile/mkcert?style=social&color=white)](https://github.com/FiloSottile/mkcert/stargazers) | BSD-3-Clause | Zero-config tool to make locally trusted development certificates with any names you'd like. Creates a local CA installed in system trust stores. Perfect for development environments. 🛠️ |
| **[Lego](https://github.com/go-acme/lego)** | [![Stars](https://img.shields.io/github/stars/go-acme/lego?style=social&color=white)](https://github.com/go-acme/lego/stargazers) | MIT | Pure Go ACME client library and CLI. Supports 100+ DNS providers for DNS-01 challenges. Used by cert-manager, Traefik, Caddy, and many others. 📚 |
| **[acme.sh](https://github.com/acmesh-official/acme.sh)** | [![Stars](https://img.shields.io/github/stars/acmesh-official/acme.sh?style=social&color=white)](https://github.com/acmesh-official/acme.sh/stargazers) | GPL-3.0 | Pure Unix shell ACME client. No dependencies, supports 100+ DNS APIs, runs anywhere (including routers/NAS). Popular for automated certificate deployment. 🐚 |
| **[PKI.js](https://github.com/PeculiarVentures/PKI.js)** | [![Stars](https://img.shields.io/github/stars/PeculiarVentures/PKI.js?style=social&color=white)](https://github.com/PeculiarVentures/PKI.js/stargazers) | BSD-3-Clause | Pure JavaScript library for PKI operations (X.509, CMS, CSR, OCSP, TSP, CRL) in browsers and Node.js. No native dependencies. 🌐 |

### Framework Selection Guide 🧭

| Use Case | Recommended Project(s) |
|----------|------------------------|
| **Internal PKI with automated mTLS & SSH certificates** | **step-ca** — most modern, developer-friendly; single-command issuance, ACME, automated renewal 🚀 |
| **Enterprise-grade CA with full protocol support & HSM integration** | **EJBCA** — highest-ranked open-source option; scales to large certificate volumes 🏢 |
| **Red Hat ecosystem deployments** | **Dogtag** — enterprise CA capabilities, native RHEL/Fedora integration 🎩 |
| **Workflow-driven issuance with custom enrollment logic** | **OpenXPKI** — customizable X.509 workflows ⚙️ |
| **Kubernetes-native certificate automation** | **cert-manager** — de facto standard for K8s TLS ☸️ |
| **Development/local trusted certificates** | **mkcert** — zero-config, installs local CA in system trust 🛠️ |
| **Discovery & lifecycle orchestration across existing PKI estate** | Open-source CAs issue certificates but don't discover them — **Venafi** or **Keyfactor** fill that gap with commercial CLM 🔍 |

---

## How to Contribute 🤝

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing format).
3. **Include**: name, link, 1–2 sentence description, pricing (SaaS), free tier/trial details, company size, license (OSS), GitHub_Stars (OSS), and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

Star the repo ⭐ if you find it useful!

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Public CAs vs. private PKI**: DigiCert, Let's Encrypt, Sectigo, GlobalSign, and Entrust issue **publicly trusted** certificates for browser-facing HTTPS. step-ca, EJBCA, Dogtag, OpenCA, OpenXPKI, Vault PKI, and others are **private CAs** for internal services, mTLS, and device identity—their certificates are not trusted by browsers by default. AWS Private CA is a managed private CA. These serve different trust domains.
- **Cloudflare CA is not yet available**: Announced for Q1 2027 production, pending root program approval. Standard MTC issuance is planned to be free, but this is a statement of intent, not a current service.
- **Certificate validity periods are shrinking**: Sectigo notes the industry is moving toward a **47-day standard**, making automated renewal critical. Multi-year subscriptions lock in pricing but still require frequent reissuance.
- **Open-source CAs require operational ownership**: Hosting, HSM integration (if required), high availability, backup of CA keys, and security hardening are your responsibility. A compromised CA key undermines all certificates it issued.
- **Licensing varies**: step-ca is Apache 2.0; EJBCA Community is LGPL; Dogtag is GPL; OpenCA and OpenXPKI have their own licenses. Verify compatibility before embedding.

---

## Support ❤️

If you find this curated list helpful, please consider supporting it:

- ⭐ **Star** this repository to show your appreciation
- 🍴 **Fork** it to create your own customized version
- 📢 **Share** it with colleagues and on social media
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution helps maintain and improve this resource

Thank you for being part of the PKI community! Together, we make certificate management more accessible and transparent. 🙏

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Public-Key-Infrastructure-PKI&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Public-Key-Infrastructure-PKI&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Public-Key-Infrastructure-PKI&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Public-Key-Infrastructure-PKI&type=date&legend=top-left)

---

**Made for security engineers, platform teams, and PKI administrators evaluating certificate authority and lifecycle management infrastructure.**  🛡️

Let's make PKI choices more open, automation-aware, and honestly scoped. 🌍
