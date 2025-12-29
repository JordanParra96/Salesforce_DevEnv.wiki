# CI/CD Pipeline

## Descripción General

Este proyecto implementa un pipeline de Integración Continua/Despliegue Continuo (CI/CD) utilizando **GitHub Actions**. El pipeline automatiza validaciones de código, pruebas y análisis de calidad para componentes Salesforce (Apex, LWC, Aura) y JavaScript.

El pipeline consta de dos workflows principales:

- **`CI`** - Se ejecuta en push a master
- **`CI on PR`** - Se ejecuta en Pull Requests

---

## Workflow: CI (Push a Master)

**Archivos:** `.github/workflows/ci.yml`

Se ejecuta automáticamente cuando hay un push a la rama `master` (excepto cambios solo en `sfdx-project.json` o `README.md`).

### Jobs del Pipeline CI

#### 1. **format-lint-lwc-tests** 🧹

Valida la calidad del código JavaScript y componentes LWC.

| Paso                     | Descripción                                         |
| ------------------------ | --------------------------------------------------- |
| **Checkout**             | Descarga el código del repositorio                  |
| **Cache npm**            | Restaura `node_modules` si existe (optimiza tiempo) |
| **Install dependencies** | Instala dependencias si no hay cache                |
| **Prettier formatting**  | Verifica el formato del código                      |
| **Lint LWC/Aura**        | Ejecuta ESLint en componentes LWC y Aura            |
| **Jest unit tests**      | Ejecuta pruebas unitarias de LWC                    |
| **Upload LWC coverage**  | Envía reporte de cobertura a Codecov                |

#### 2. **developer-org-test** 🧪

Valida y ejecuta pruebas del código Apex en una DevOrg.

| Paso                       | Descripción                                                 |
| -------------------------- | ----------------------------------------------------------- |
| **Checkout**               | Descarga el código                                          |
| **Setup PMD**              | Instala herramienta de análisis estático                    |
| **Apex PMD scan**          | Analiza clases Apex con ruleset personalizado               |
| **Install Salesforce CLI** | Instala la CLI de Salesforce                                |
| **Populate auth file**     | Crea archivo de autenticación con secreto `DEVHUB_SFDX_URL` |
| **Authenticate Dev**       | Autentica contra DevHub                                     |
| **Run Apex tests**         | Ejecuta todas las pruebas Apex                              |
| **Delete coverage temp**   | Elimina archivo de cobertura que Codecov no parsea          |
| **Upload Apex coverage**   | Envía reporte de cobertura a Codecov                        |

**Dependencias:** `format-lint-lwc-tests` debe completarse exitosamente

---

## Workflow: CI on PR (Pull Requests)

**Archivos:** `.github/workflows/ci-pr.yml`

Se ejecuta cuando se abre, modifica o reabre un Pull Request.

### Jobs del Pipeline CI on PR

#### 1. **add-labels** 🏷️

Añade etiquetas automáticas al PR basado en el nombre de la rama.

| Prefijo | Etiqueta    |
| ------- | ----------- |
| `enh_`  | enhancement |
| `mod_`  | module      |
| `proj_` | project     |

**Ejemplo:** rama `enh_new-feature` → agrega etiqueta `enhancement`

#### 2. **update-desc** 📝

Actualiza la descripción del PR con un listado de commits incluidos.

| Paso                      | Descripción                               |
| ------------------------- | ----------------------------------------- |
| **Checkout**              | Descarga el código                        |
| **Update PR description** | Obtiene commits y genera lista formateada |

**Dependencias:** `add-labels`

**Output:** Añade lista de commits con formato:

```
Commits in the PR:
- 📝 abc1234 Commit message
- 📝 def5678 Another commit
```

#### 3. **format-lint-lwc-tests** 🧹

Igual que en el workflow CI, valida código JavaScript y LWC.

#### 4. **developer-org-test** 🧪

Igual que en el workflow CI, valida código Apex y ejecuta pruebas.

**Dependencias:** `format-lint-lwc-tests`

---

## Requisitos y Secretos

### Secretos Requeridos

Para que los workflows funcionen correctamente, debe configurar estos secretos en GitHub:

| Secreto           | Descripción                            | Cómo obtenerlo                                |
| ----------------- | -------------------------------------- | --------------------------------------------- |
| `DEVHUB_SFDX_URL` | URL de autenticación SFDX para DevHub  | `sf org display --json` + codificar en base64 |
| `CODECOV_TOKEN`   | Token para subir reportes de cobertura | [Codecov.io](https://codecov.io)              |
| `GH_PAT`          | Personal Access Token (si se necesita) | Generado en GitHub Settings                   |

### Variables de Entorno

- `GH_TOKEN`: Token para GitHub CLI (usa `${{ github.token }}` automáticamente)
- `GITHUB_TOKEN`: Token automático de GitHub Actions

---

## Flujo de Ejecución

### En Push a Master

```
master push
    ↓
[format-lint-lwc-tests]
    ├─ Prettier formatting
    ├─ Lint LWC/Aura
    ├─ Jest tests
    └─ Upload LWC coverage
    ↓
[developer-org-test]
    ├─ Apex PMD scan
    ├─ Apex tests
    └─ Upload Apex coverage
```

### En Pull Request

```
Pull Request abierto
    ↓
[add-labels]
    ├─ Analiza nombre de rama
    └─ Agrega etiqueta
    ↓
[update-desc]
    ├─ Obtiene commits
    └─ Actualiza descripción
    ↓
[format-lint-lwc-tests]
    └─ Mismo que en CI
    ↓
[developer-org-test]
    └─ Mismo que en CI
```

---

## Herramientas Utilizadas

### Análisis de Código

| Herramienta  | Propósito                   | Configuración |
| ------------ | --------------------------- | ------------- |
| **Prettier** | Formatea código JavaScript  | `.prettierrc` |
| **ESLint**   | Linta código JavaScript/LWC | `.eslintrc`   |
| **PMD**      | Analiza estático Apex       | `ruleset.xml` |

### Testing

| Herramienta        | Propósito                |
| ------------------ | ------------------------ |
| **Jest**           | Pruebas unitarias de LWC |
| **Salesforce CLI** | Pruebas de Apex          |

### Cobertura

- **Codecov.io** - Repositorio central de reportes de cobertura
- Flags: `LWC` y `Apex` para separar reportes

---

## Monitoreo y Debugging

### Ver logs del workflow

1. Ir a **Actions** en el repositorio
2. Seleccionar el workflow ejecutado
3. Hacer clic en el job para ver detalles
4. Expandir pasos individuales para ver logs

### Problemas Comunes

#### ❌ "Missing DEVHUB_SFDX_URL secret"

- **Causa:** Secreto no configurado
- **Solución:** Añadir `DEVHUB_SFDX_URL` en Settings → Secrets

#### ❌ "Cache not found"

- **Causa:** Primera ejecución o cambio en `package-lock.json`
- **Solución:** Esperado, se generará cache en próxima ejecución

#### ❌ "No LWC components found"

- **Causa:** Sin archivos LWC en `force-app/main/default/lwc/`
- **Solución:** Se salta paso, no es error crítico

---

## Buenas Prácticas

### ✅ Nomenclatura de Ramas

- `enh_nueva-funcionalidad` → Se etiqueta como `enhancement`
- `mod_refactor-componente` → Se etiqueta como `module`
- `proj_nuevo-proyecto` → Se etiqueta como `project`

### ✅ Commits

- Escribir mensajes descriptivos
- Se mostrarán automáticamente en descripción de PR

### ✅ Antes de Push

- Ejecutar localmente: `npm run prettier:verify`
- Ejecutar localmente: `npm run lint`
- Ejecutar localmente: `npm run test:unit:coverage`

---

## Referencias

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Salesforce CLI Documentation](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/)
- [PMD Documentation](https://pmd.github.io/)
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Codecov Documentation](https://docs.codecov.io/)
