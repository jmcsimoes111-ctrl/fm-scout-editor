# FM26 Scout & Editor (macOS)

Aplicação nativa gratuita para **macOS 14+ (Apple Silicon — M1/M2/M3/M4)** dedicada a **scouting avançado**, **análise de plantel e equipa técnica** e **edição segura em tempo real** no **Football Manager 26** (`26.3.2.2329565`).

✅ **100% Gratuita** • ✅ **Funciona com SIP ativado** (sem `sudo` nem desativar proteções do macOS) • ✅ **Leitura ao vivo rápida**

---

## Transferir (Download)

- **Última versão (macOS Apple Silicon):** [**Transferir FM26 Scout & Editor v1.1.0 (.dmg — 4,3 MB)**](https://github.com/jmcsimoes111-ctrl/fm26-scout-editor/releases/latest)

### Verificação de Integridade (`SHA-256`)
```text
30323a50f207da066872ce67333e25815192e601e36960710579f2a46c8b4c16  FM26-Scout-Editor-1.1.0-arm64.dmg
```

---

## Funcionalidades Principais

- **Scouting Hub & Editor de Jogadores:** pesquisa instantânea (insensível a acentos e multi-palavra) em mais de 43.000 jogadores ao vivo, presets (*Wonderkids*, *Jóias Sub-19*, *Bargains*, *Fim de Contrato*, *Agentes Livres*, *Mentalidade Elite*), atributos ocultos, fadiga/descanso (`jadedness`), gráfico radar, comparação lado a lado (até 3 jogadores) e exportação de shortlists em CSV.
- **Clubes, Análise de Plantel & Equipa Técnica:** compara pontos fortes e fracos do teu plantel e da equipa técnica face aos rivais da liga, profundidade por posição, cobertura das 18 funções de staff e edição ao vivo das finanças.
- **Staff & Melhores Opções por Função:** pesquisa em mais de 23.000 elementos de staff ordenados por estrelas (`★`) para 23 funções do FM26 e edição direta dos 24 atributos.
- **Fila Segura, Desfazer & Backups `.fm`:** revê alterações antes de aplicar (`⌘S`), desfaz/refaz (`⌘Z` / `⇧⌘Z`) com rollback automático, e faz cópias de segurança/reposição dos teus saves `.fm` diretamente na app (`⌘?`).

---

## Como Instalar e Usar no macOS

1. Abre o ficheiro **`FM26-Scout-Editor-1.1.0-arm64.dmg`** e arrasta **FM26 Scout & Editor.app** para **Aplicações**.
2. **Primeira abertura:** como esta versão gratuita não usa certificado pago *Developer ID* da Apple, o macOS pode mostrar um aviso do Gatekeeper na 1.ª abertura:
   - Abre **Definições do Sistema → Privacidade e Segurança** e clica em **Abrir Mesmo Assim**, **ou**
   - Executa no Terminal:
     ```bash
     xattr -dr com.apple.quarantine "/Applications/FM26 Scout & Editor.app"
     ```
3. **Ligar ao FM26 ao vivo (com SIP ligado):**
   - Fecha o FM26 caso já esteja aberto.
   - Abre o FM26 clicando em **Abrir FM** dentro da aplicação.
   - Carrega o teu save dentro do jogo e pressiona **`⌘L` (Carregar Save)**.

> **Transparência:** CA/PA, condição, fadiga (`jadedness`), ritmo, moral, todos os 60 atributos de jogadores, todos os 24 atributos + CA/PA de staff e finanças do clube gravam diretamente na RAM do FM26 (`26.3.2`). Campos ainda não calibrados em RAM (lesões, transferências futuras, contrato e instalações) estão sinalizados como *"Só Workspace"*.

---

## Apoiar o Projeto (Revolut)

Esta aplicação é **100% gratuita** e sem funcionalidades bloqueadas. Se te poupou tempo no FM26 e quiseres apoiar a manutenção e futuras versões (novos patches e FM27), podes fazer um donativo voluntário via Revolut:

- **Revolut:** [https://revolut.me/jooduc31](https://revolut.me/jooduc31) (`@jooduc31`)

---

*Aviso Legal: Ferramenta independente sem afiliação, patrocínio ou endosso da Sports Interactive ou da SEGA. Football Manager é marca registada dos respetivos titulares.*
