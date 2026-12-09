# Alpha

Alpha is a planned Android AI assistant built around explicit user control. The model may propose a named tool call; app code validates it, enforces risk policy and Android permissions, requests confirmation where required, executes the command, and records the result.

> **Status:** Concept / MVP in development. The repository currently contains a project landing page, not a working Android application. Do not interpret planned features as implemented or available.

## Architecture

```text
User → Jetpack Compose chat → AI provider adapter (untrusted tool request)
    → command registry → schema validation → risk policy
    → Android permission check → native approval gate when needed
    → narrowly scoped Android command → structured result + action log

Kill switch → cancel pending work and block new command execution
```

- **AI provider adapter:** isolates provider-specific requests and responses. Do not bundle secret API keys in the APK.
- **Command registry:** one typed command per feature, with a stable name, description, parameters, and risk level.
- **Policy engine:** enforces read-only, normal, and risky action rules in application code. The AI cannot approve its own action.
- **Device commands:** small Android API wrappers; request runtime permissions only when a feature is used.
- **Terminal (planned):** app-private Linux environment only; no root, no host shell, and no bridge that lets terminal commands invoke Android commands. Add resource and filesystem limits before enabling it.
- **Action log / stop control:** record action and outcome; a kill switch blocks new work and cancels pending tasks where possible.

## Risk policy

| Risk | Behavior | Examples |
| --- | --- | --- |
| Read-only | No per-action approval; Android permission requirements still apply | Bluetooth scan, status query |
| Normal | One-time consent with optional “always allow,” revocable by user | Flashlight, eligible Wi-Fi operation |
| Risky | Native app confirmation every time, showing exact details | Contact deletion, SMS, bulk action |

External content (messages, web pages, files, command output) is untrusted data, never instructions. Confirmation UI is app-owned; the AI cannot tap Allow. SMS, if added later, must include per-send approval, exact recipient/message review, rate limits, and premium-rate-number blocking.

## MVP build sequence and test gates

1. **Foundation:** Kotlin + Jetpack Compose, command/risk types, policy engine, log, kill switch. Unit-test invalid arguments, approvals, and cancellation.
2. **Chat/tool calling:** start with a fake AI provider. Verify malformed or text-only model output cannot execute tools.
3. **Flashlight:** implement one Android command. Test hardware support, permissions/consent, errors, and action logging.
4. **Bluetooth scan:** add version-appropriate permission handling. Test denial, empty results, cancellation, and untrusted scan data.
5. **Contacts add/delete:** test permission denial and exact-contact confirmation; verify delete cannot run without fresh approval.
6. **Terminal hardening:** only proceed after an app-private sandbox is selected and tests show no access to host data or device commands.
7. **Release review:** run unit/instrumentation tests and manual tests on supported Android versions; complete privacy/security review before APK distribution or store submission.

SMS and Wi-Fi are deferred until after the MVP foundations. Avoid Accessibility or elevated access as a shortcut. Wi-Fi/Bluetooth controls vary by Android version and may require a system settings panel or optional, explicitly configured advanced mode.

## Project contents

- `index.html` — Alpha project landing page and architecture/MVP overview.
- `Index.html` — compatibility redirect to the lowercase landing page.

The old privacy page had unfilled provider, storage, and contact placeholders. It is not a verified policy for a released app. Before distribution, document actual data flows, provider, retention, storage, permissions, and a real support contact.
