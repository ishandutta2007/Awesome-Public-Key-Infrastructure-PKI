# Awesome-Public-Key-Infrastructure-PKI

# Top Public Key Infrastructure (PKI) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Certificate Authorities, Certificate Lifecycle Management & Self-Hosted PKI*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Public Key Infrastructure (PKI)**. These tools issue, manage, and revoke digital certificates—the trust anchors behind HTTPS, mutual TLS, code signing, and device identity. The category spans public CAs (DigiCert, Let's Encrypt, Cloudflare's forthcoming CA), enterprise certificate lifecycle management (CLM) platforms (Venafi, Keyfactor), and self-hosted PKI software (step-ca, EJBCA).

**Examples** include Cloudflare Certificate Authority, DigiCert, Let's Encrypt, Sectigo, GlobalSign, Entrust, Venafi, Keyfactor, Smallstep, AWS Private CA, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong and mature open-source foundation** at the private PKI layer. **step-ca** is a modern, lightweight online CA with ACME support, automated renewal, and SSH certificate issuance—designed for internal PKI and zero-trust architectures . **EJBCA** is the enterprise-grade open-source CA with the highest ranking in independent comparisons, supporting complex PKI hierarchies, HSMs, and multiple enrollment protocols . **Dogtag Certificate System** is another enterprise-class open-source CA for large-scale deployments . The gap versus commercial CLM platforms (Venafi, Keyfactor) is discovery and lifecycle orchestration: open-source CAs issue certificates, but finding every certificate across your infrastructure and enforcing policy-driven renewal at scale requires additional tooling.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Certificate Authority](https://blog.cloudflare.com/)**  
  Announced September 2026: Cloudflare is becoming a public CA, issuing both classical TLS certificates and **post-quantum Merkle Tree Certificates (MTCs)**. Standard MTC issuance is planned to be **free**, with production targeted for Q1 2027 pending root program approval. MTCs make Certificate Transparency structural—a certificate cannot exist outside the published Merkle tree. Cloudflare's ACME infrastructure is forked from Let's Encrypt's Boulder software . **Caveat**: Not yet generally available; classical CA services are forthcoming.

- **[DigiCert](https://www.digicert.com/)**  
  Enterprise CA with the widest range of TLS/SSL certificate types (OV, EV, wildcard, multi-domain). Pricing: Basic OV from **$31/month** ($372/year), EV from **$45/month** ($540/year) . DigiCert CertCentral is a widely deployed certificate lifecycle management platform. 97% of the world's largest banks trust DigiCert EV/OV certificates . Offers post-quantum sandbox and eIDAS-qualified certificates.

- **[Let's Encrypt](https://letsencrypt.org/)**  
  Free, automated, open-to-anyone public CA using the ACME protocol. Issuance requires domain validation via DNS record or HTTP resource, then a signed CSR. Certificates are logged to Certificate Transparency. The benchmark for automated, browser-trusted TLS at zero cost . Post-quantum certificates are planned for 2027 .

- **[Sectigo](https://sectigo.com/)**  
  Commercial CA with multi-domain DV, OV, and EV certificates. Pricing: Multi-domain DV from **¥2,970/year** (~$410), OV from **¥4,999.80/year** (~$690), EV from **¥6,499.80/year** (~$900) . Notes that certificate validity periods are shrinking toward a **47-day standard**, making multi-year subscriptions a cost-management strategy.

- **[GlobalSign](https://www.globalsign.com/)**  
  Commercial CA with DV, OV, EV, multi-domain, and wildcard certificates. OV certificates typically **¥3,000–4,000/year** (~$420–560) for one year; OV/EV validation can complete in 1–3 business days. Positions OV as the enterprise default (58% of enterprise deployments) and EV for financial/government use .

- **[Entrust](https://www.entrust.com/)**  
  Commercial CA with Standard Plus OV certificates at **$199/year** for one domain, with additional domains available up to 250 per certificate. Unlimited reissues and server licenses included. Entrust Certificate Services platform provides lifecycle management .

- **[Venafi (CyberArk)](https://www.venafi.com/)**  
  Enterprise machine identity management platform (Trust Protection Platform 25.1). Provides discovery, policy-driven lifecycle management, and provisioning for certificates and private keys across network devices, applications, and cloud environments . The benchmark for enterprise CLM scale and governance.

- **[Keyfactor](https://www.keyfactor.com/)**  
  Trust control plane for cryptographic identities. Combines **discovery** (cloud, on-prem, endpoints, code repos), **risk analysis** (expired assets, weak crypto, quantum risk), **provisioning** (modern PKI, code signing), **orchestration** (automated renewal/rotation), and **governance** (policy enforcement, RBAC). Customers report 10× reduction in signing costs and 80% decrease in key ceremony costs .

- **[AWS Private CA](https://aws.amazon.com/privateca/)**  
  Managed private certificate authority service for internal PKI. Supports RSA, ECDSA, and **ML-DSA (post-quantum)** algorithms. Issues X.509 certificates for TLS, user/device authentication, code signing, and OCSP. Regional resource; cannot be copied between regions. Integrates with ACM for certificate deployment to AWS services .

## Open-Source GitHub Projects

- **[step-ca (Smallstep)](https://github.com/smallstep/certificates)**  
  Modern, open-source online certificate authority (Apache 2.0) designed for **automated certificate management**. Provides a lightweight, horizontally scalable CA with ACME support, automated renewal via the step CLI and Go SDK, SSH certificate issuance, and single-command certificate generation (`step ca certificate`). Positioned as "more than a CA"—it fills the gaps (root distribution, renewal automation, secure key generation) that keep internal PKI out of reach for most teams . Ranked #2 in independent 2026 PKI software comparisons (7.5/10) . **Best for**: internal PKI, zero-trust mTLS, and teams wanting automated certificate lifecycle without enterprise CLM overhead.

- **[EJBCA (Keyfactor Community)](https://github.com/Keyfactor/ejbca-ce)**  
  Enterprise-grade open-source certificate authority (LGPL) for Linux, Windows, macOS, and web. Ranked **#1 in independent 2026 PKI software comparisons** (7.6/10) . Supports complex PKI hierarchies (root, intermediate, sub-CAs), multiple enrollment protocols (ACME, SCEP, EST, CMP), HSM integration, certificate profiles, and high-availability deployments. **Best for**: organizations needing a full-featured, production-grade CA with enterprise protocol support and the option to scale to large certificate volumes.

- **[Dogtag Certificate System](https://github.com/dogtagpki/pki)**  
  Enterprise-class open-source certificate authority for deploying PKI at scale. Originally developed by Red Hat for Fedora and Red Hat Enterprise Linux certificate management. Supports CA, KRA (key recovery authority), OCSP, and TKS (token key service) subsystems . **Best for**: large-scale PKI deployments in Red Hat-centric environments.

- **[OpenCA PKI](https://github.com/openca/openca-base)**  
  Open-source certificate authority for Linux, Windows, macOS, and web. Sets up and manages a complete PKI including CA, RA (registration authority), and OCSP responder. Ranked #6 in independent 2026 comparisons (5.9/10) . **Best for**: organizations wanting a traditional PKI hierarchy with RA workflows.

- **[OpenXPKI](https://github.com/openxpki/openxpki)**  
  Open-source PKI software for Linux and web, focused on **customizable X.509v3 certificate workflows** and enrollment. Ranked #10 in independent 2026 comparisons (5.7/10) . **Best for**: teams needing workflow-driven certificate issuance with custom enrollment logic.

### Additional Strong Open-Source Options

- **XiPKI** — Open-source PKI for Linux and macOS providing CA, RA, and OCSP functions with certificate protocol support. Ranked #12 in 2026 comparisons (5.7/10) .
- **CFSSL (Cloudflare)** — Cloudflare's PKI/TLS toolkit (BSD-2-Clause) for certificate signing, verification, and bundling. Lighter than step-ca or EJBCA; useful as a signing library rather than a full CA platform.
- **Boulder** — Let's Encrypt's ACME CA implementation (MPL 2.0), the software behind the public CA. Cloudflare forked Boulder for its forthcoming CA . Self-hosting Boulder is non-trivial and primarily of interest to CA operators, not internal PKI users.

**Frameworks for building custom systems**: For **internal PKI with automated mTLS and SSH certificates**, **step-ca** is the most modern and developer-friendly open-source choice—single command issuance, ACME support, and automated renewal . For **enterprise-grade CA with full protocol support and HSM integration**, **EJBCA** is the highest-ranked open-source option and can scale to large certificate volumes . For **Red Hat ecosystem deployments**, **Dogtag** provides enterprise CA capabilities. For **workflow-driven issuance with custom enrollment**, **OpenXPKI** offers customizable X.509 workflows. For **discovery and lifecycle orchestration across an existing PKI estate**, open-source CAs issue certificates but do not discover them—Venafi or Keyfactor fill that gap with commercial CLM .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Public CAs vs. private PKI**: DigiCert, Let's Encrypt, Sectigo, GlobalSign, and Entrust issue **publicly trusted** certificates for browser-facing HTTPS. step-ca, EJBCA, Dogtag, OpenCA, and OpenXPKI are **private CAs** for internal services, mTLS, and device identity—their certificates are not trusted by browsers by default. AWS Private CA is a managed private CA. These serve different trust domains.
- **Cloudflare CA is not yet available**: Announced for Q1 2027 production, pending root program approval. Standard MTC issuance is planned to be free, but this is a statement of intent, not a current service .
- **Certificate validity periods are shrinking**: Sectigo notes the industry is moving toward a **47-day standard**, making automated renewal critical. Multi-year subscriptions lock in pricing but still require frequent reissuance .
- **Open-source CAs require operational ownership**: Hosting, HSM integration (if required), high availability, backup of CA keys, and security hardening are your responsibility. A compromised CA key undermines all certificates it issued.
- **Licensing varies**: step-ca is Apache 2.0 ; EJBCA Community is LGPL ; Dogtag is GPL ; OpenCA and OpenXPKI have their own licenses. Verify compatibility before embedding.

---

**Made for security engineers, platform teams, and PKI administrators evaluating certificate authority and lifecycle management infrastructure.**  
Let's make PKI choices more open, automation-aware, and honestly scoped.
