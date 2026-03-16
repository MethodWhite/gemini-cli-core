# Contribución de Mejoras de Seguridad a Google Gemini CLI

## Resumen Ejecutivo

Este documento describe el plan para contribuir mejoras de seguridad al repositorio oficial de [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli), específicamente enfocadas en:

1. **Supply Chain Security** - Seguridad en la cadena de suministro de dependencias
2. **Windows Endpoint Hardening** - Hardening para endpoints Windows
3. **Security Monitoring** - Monitoreo continuo de seguridad

## Autor

**MethodWhite Security**
- GitHub: https://github.com/methodwhite
- Email: MethodWhite@proton.me

## Paquetes de Seguridad Publicados

| Paquete | Versión | Descripción |
|---------|---------|-------------|
| `@methodwhite/ws` | `8.19.0-secure.1` | WebSocket con protección DoS |
| `@methodwhite/extract-zip` | `2.0.1-secure.1` | Extract ZIP con validación de seguridad |
| `@methodwhite/undici` | `7.24.3-secure.1` | HTTP client con hardening |
| `@methodwhite/tar` | `7.5.11-secure.1` | TAR con validación de integridad |
| `@methodwhite/request` | `2.88.2-secure.2` | Request hardened y seguro |
| `@methodwhite/defender-core-monitor` | `1.0.0` | Monitor de Windows Defender |
| `@methodwhite/auto-hardening` | `1.0.0` | Hardening automático CIS/NIST |

## Mejoras Propuestas

### 1. Supply Chain Security Enhancements

**Problema identificado:**
- Dependencias de terceros sin verificación de integridad
- Falta de monitoreo de vulnerabilidades en tiempo real
- Riesgo de ataques tipo "dependency confusion"

**Solución propuesta:**
- Implementar verificación de integridad de dependencias usando hashes criptográficos
- Integrar escaneo automático de vulnerabilidades en el pipeline de CI/CD
- Añadir detección de dependencias sospechosas o maliciosas

**Basado en:** `@methodwhite/defender-core-monitor`

### 2. Windows Defender Core Isolation Integration

**Problema identificado:**
- Gemini CLI se ejecuta sin verificar el estado de seguridad del endpoint
- No hay validación de Core Isolation/VBS
- Riesgo de ejecución en sistemas comprometidos

**Solución propuesta:**
- Verificar estado de Windows Defender antes de ejecutar
- Validar Core Isolation y Credential Guard
- Alertar al usuario si el sistema no cumple requisitos mínimos de seguridad

**Basado en:** `@methodwhite/defender-core-monitor` + `security-hardening.ps1`

### 3. Automatic Security Hardening

**Problema identificado:**
- Configuraciones de seguridad por defecto no óptimas
- Telemetría y permisos excesivos
- Falta de hardening automático para entornos enterprise

**Solución propuesta:**
- Script de hardening automático basado en CIS/NIST
- Desactivación de telemetría innecesaria
- Configuración segura de permisos y credenciales

**Basado en:** `@methodwhite/auto-hardening`

## Proceso de Contribución

### Paso 1: Fork del Repositorio

```bash
# Crear fork en GitHub
# https://github.com/google-gemini/gemini-cli/fork

# Clonar tu fork
git clone https://github.com/methodwhite/gemini-cli.git
cd gemini-cli

# Añadir upstream
git remote add upstream https://github.com/google-gemini/gemini-cli.git
```

### Paso 2: Configurar Entorno de Desarrollo

```bash
# Instalar dependencias
npm install

# Configurar autenticación
npm run auth

# Ejecutar tests
npm run preflight
```

### Paso 3: Implementar Mejoras

#### 3.1 Crear Rama de Feature

```bash
git checkout -b feature/supply-chain-security
```

#### 3.2 Añadir Módulo de Security Monitoring

Crear `packages/core/src/security/supply-chain-monitor.ts`:

```typescript
/**
 * Supply Chain Security Monitor
 * Monitors dependency integrity and detects vulnerabilities
 * 
 * Based on @methodwhite/defender-core-monitor
 */

import { integrity } from 'node:crypto';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';

export class SupplyChainMonitor {
  private expectedHashes: Map<string, string>;

  constructor() {
    this.expectedHashes = new Map();
    this.loadExpectedHashes();
  }

  /**
   * Verify integrity of installed dependencies
   */
  async verifyDependencies(): Promise<VerificationResult> {
    const results: VerificationResult = {
      valid: [],
      invalid: [],
      missing: [],
      vulnerabilities: []
    };

    // TODO: Implement dependency verification logic
    
    return results;
  }

  /**
   * Check for known vulnerabilities in dependencies
   */
  async checkVulnerabilities(): Promise<VulnerabilityReport> {
    // TODO: Integrate with npm audit API or similar
    const report: VulnerabilityReport = {
      critical: [],
      high: [],
      medium: [],
      low: []
    };

    return report;
  }
}
```

#### 3.3 Añadir Verificación de Windows Security

Crear `packages/core/src/security/windows-security-check.ts`:

```typescript
/**
 * Windows Security State Checker
 * Validates Windows Defender, Core Isolation, and security policies
 */

import { execSync } from 'node:child_process';

export interface WindowsSecurityState {
  defenderEnabled: boolean;
  coreIsolationEnabled: boolean;
  credentialGuardEnabled: boolean;
  secureBootEnabled: boolean;
}

export class WindowsSecurityChecker {
  async checkSecurityState(): Promise<WindowsSecurityState> {
    const state: WindowsSecurityState = {
      defenderEnabled: await this.checkDefender(),
      coreIsolationEnabled: await this.checkCoreIsolation(),
      credentialGuardEnabled: await this.checkCredentialGuard(),
      secureBootEnabled: await this.checkSecureBoot()
    };

    return state;
  }

  private async checkDefender(): Promise<boolean> {
    try {
      const output = execSync(
        'powershell -Command "Get-MpPreference | Select-Object DisableRealtimeMonitoring"',
        { encoding: 'utf8' }
      );
      return !output.includes('True');
    } catch {
      return false;
    }
  }

  private async checkCoreIsolation(): Promise<boolean> {
    try {
      const output = execSync(
        'powershell -Command "Get-ComputerInfo | Select-Object DeviceGuardSecurityServicesConfigured"',
        { encoding: 'utf8' }
      );
      return output.includes('HypervisorEnforcedCodeIntegrity');
    } catch {
      return false;
    }
  }

  // TODO: Implement remaining checks
}
```

### Paso 4: Integrar en el CLI

Modificar `packages/cli/src/main.ts` para añadir verificaciones de seguridad:

```typescript
import { SupplyChainMonitor } from './security/supply-chain-monitor';
import { WindowsSecurityChecker } from './security/windows-security-check';

async function main() {
  // Run security checks before starting CLI
  const securityMonitor = new SupplyChainMonitor();
  const verification = await securityMonitor.verifyDependencies();

  if (verification.invalid.length > 0) {
    console.warn('⚠️  Warning: Some dependencies failed integrity checks:');
    verification.invalid.forEach(dep => {
      console.warn(`   - ${dep.name}: expected ${dep.expectedHash}, got ${dep.actualHash}`);
    });
    
    if (!process.argv.includes('--skip-security-check')) {
      console.error('Use --skip-security-check to bypass this check (not recommended)');
      process.exit(1);
    }
  }

  // Windows-specific security checks
  if (process.platform === 'win32') {
    const winSecurityChecker = new WindowsSecurityChecker();
    const winState = await winSecurityChecker.checkSecurityState();

    if (!winState.defenderEnabled || !winState.coreIsolationEnabled) {
      console.warn('⚠️  Windows Security Warning:');
      if (!winState.defenderEnabled) {
        console.warn('   - Windows Defender is disabled');
      }
      if (!winState.coreIsolationEnabled) {
        console.warn('   - Core Isolation is not enabled');
      }
      console.warn('   Consider running security hardening before using Gemini CLI');
    }
  }

  // Continue with normal CLI initialization...
}
```

### Paso 5: Añadir Documentación

Crear `docs/security/supply-chain-security.md`:

```markdown
# Supply Chain Security

Gemini CLI includes built-in supply chain security features to protect against
malicious dependencies and ensure integrity of the installation.

## Features

- **Dependency Integrity Verification**: Automatically verifies cryptographic
  hashes of installed dependencies
- **Vulnerability Scanning**: Checks for known vulnerabilities in dependencies
- **Windows Security Validation**: Validates Windows Defender and Core Isolation

## Configuration

Add to `~/.gemini/settings.json`:

```json
{
  "security": {
    "enableSupplyChainMonitoring": true,
    "enableWindowsSecurityChecks": true,
    "failOnIntegrityViolation": true
  }
}
```

## Credits

Security features inspired by contributions from:
- MethodWhite Security (@methodwhite)
- @methodwhite/defender-core-monitor
- @methodwhite/auto-hardening
```

### Paso 6: Tests y Validación

```bash
# Ejecutar tests
npm test

# Ejecutar preflight check
npm run preflight

# Build de producción
npm run build
```

### Paso 7: Crear Pull Request

1. **Commit de cambios:**

```bash
git add .
git commit -m "feat: add supply chain security monitoring

- Add SupplyChainMonitor class for dependency integrity verification
- Add WindowsSecurityChecker for endpoint validation
- Integrate security checks in CLI startup
- Add documentation for security features

Based on security research and tools from @methodwhite:
- @methodwhite/defender-core-monitor
- @methodwhite/auto-hardening

Security: improve supply chain security
"
```

2. **Push a tu fork:**

```bash
git push origin feature/supply-chain-security
```

3. **Crear PR en GitHub:**

- Ir a https://github.com/google-gemini/gemini-cli/pulls
- Click "New Pull Request"
- Seleccionar tu fork y rama
- Título: `feat: add supply chain security monitoring`
- Descripción: Incluir resumen de mejoras y créditos

## Checklist de Seguridad

- [ ] Análisis de vulnerabilidades completado
- [ ] Tests de seguridad implementados
- [ ] Documentación actualizada
- [ ] Créditos a contribuidores incluidos
- [ ] Revisión de código completada
- [ ] Preflight checks pasan

## Recursos

- [Google CLA](https://cla.developers.google.com/) - Firmar antes de contribuir
- [Contributing Guidelines](https://github.com/google-gemini/gemini-cli/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/google-gemini/gemini-cli/security)
- [MethodWhite Security Tools](https://github.com/methodwhite/security-tools)

---

*Documento creado por MethodWhite Security para contribuir mejoras al ecosistema Google Gemini CLI*
