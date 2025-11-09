# moku-llm-annotated

**LLM-Friendly Fork of Liquid Instruments Moku Python Library**

> This is an experimental, annotated version of the official [moku](https://pypi.org/project/moku/) library (v4.0.3.1) with embedded AI assistant guidance

---

## What is this?

This is a **drop-in replacement** for the official Liquid Instruments `moku` Python library, enhanced with:
- ✨ **@CLAUDE annotations** in source files pointing to important APIs
- 📚 **3-tier AI-navigable documentation** (llms.txt, CLAUDE.md, source code)
- 🔍 **Session introspection guides** for querying running device state
- 🤖 **LLM-optimized** for AI-assisted Moku development

**Base version**: moku 4.0.3.1 (from PyPI)
**Upstream**: https://pypi.org/project/moku/ (official Liquid Instruments library)

---

## Installation

```bash
# Clone this repo
git clone <this-repo-url>
cd moku-llm-annotated

# Install as editable package (replaces official moku)
pip install -e .

# Or use with uv
uv pip install -e .
```

**Important**: This will replace the official `moku` package in your environment. To revert:
```bash
pip uninstall moku
pip install moku  # Reinstalls official version from PyPI
```

---

## What's Different?

### @CLAUDE Annotations in Source Files

Key source files now contain inline comments guiding LLMs to important APIs:

**`moku/instruments/_mim.py`** (Session Introspection):
```python
# @CLAUDE: This is the KEY FILE for Moku session introspection!
#
# IMPORTANT APIS:
# - get_instruments() → Query instruments in each slot
# - get_connections() → Query MCC routing
# - get_frontend() → Query input settings (impedance, coupling, attenuation)
# - get_output() → Query output settings (gain)
# - get_dio() → Query DIO configuration (Go/Delta only)
```

**`moku/__init__.py`** (Session Management):
```python
# @CLAUDE: KEY APIS FOR SESSION HANDOFFS:
# - claim_ownership(persist_state=True) → Server-side state retention
# - relinquish_ownership() → Clean session termination
# - Context manager support → Automatic cleanup
```

**`moku/session.py`** (HTTP Session Keys):
```python
# @CLAUDE: This file handles HTTP API communication and session key management
# - session_key: Exclusive access token from claim_ownership()
# - sk_name = "Moku-Client-Key": HTTP header for session key
```

**`moku/instruments/_cloudcompile.py`** (Control Registers):
```python
# @CLAUDE: CloudCompile instrument - Custom FPGA bitstreams
# - set_control(idx, value) → Set single CR0-CR31 register
# - get_control(idx) → Read single register value
# - set_controls({...}) → Bulk set multiple registers
```

### 3-Tier AI Documentation

**Tier 1: `llms.txt`** (~800-1000 tokens)
- Quick orientation for AI assistants
- Key classes, basic usage, common tasks
- Pointers to Tier 2 for deeper context

**Tier 2: `CLAUDE.md`** (~3500-5000 tokens)
- Comprehensive API guide
- Session introspection deep dive
- Integration patterns with moku-models
- Model alignment assessment

**Tier 3: Source code** (only when needed)
- Annotated with @CLAUDE comments
- Points to important functions and patterns

**Token Efficiency**: Loading Tier 1 + Tier 2 = ~4,800 tokens (vs ~50,000+ for full source)

---

## Key Discoveries Documented

### 1. Session Introspection APIs

The moku library provides comprehensive APIs to query running device state:

```python
from moku.instruments import MultiInstrument

moku = MultiInstrument(ip='192.168.1.100', platform_id=2)

# Query deployed instruments
instruments = moku.get_instruments()
# → ['CloudCompile', 'Oscilloscope', '', '']

# Query routing configuration
connections = moku.get_connections()
# → [{'source': 'Input1', 'destination': 'Slot1InA'}, ...]

# Query frontend settings
frontend = moku.get_frontend(channel=1)
# → {'impedance': '1MOhm', 'coupling': 'DC', 'attenuation': '0dB'}

# Query output settings
output = moku.get_output(channel=1)
# → {'output_gain': '0dB'}

# Query DIO config (Moku:Go and Moku:Delta only)
dio = moku.get_dio()
# → {'direction': [0, 0, 1, 1, ...]}  # 0=In, 1=Out
```

**See**: `moku/instruments/_mim.py` lines 185-238 (now annotated with @CLAUDE)

### 2. Graceful Session Handoffs

The `persist_state` parameter enables server-side state retention across sessions:

```python
# Session 1
moku = MultiInstrument(ip='192.168.1.100', platform_id=2)
# ... configure instruments, routing ...
moku.relinquish_ownership()

# Session 2 (different Python process, possibly different machine)
moku = MultiInstrument(ip='192.168.1.100', platform_id=2, persist_state=True)
# Previous instrument configuration is automatically restored!
```

**How it works**:
- Server-side state persistence (not client-side)
- Retains: instrument deployments, routing, instrument settings
- Does NOT retain: frontend/output/DIO settings (device-level, not session-level)

**See**: `moku/__init__.py` lines 249-298 (now annotated with @CLAUDE)

### 3. Session Key Management

All API requests after `claim_ownership()` carry a session key for exclusive device access:

```python
# Session key lifecycle:
# 1. claim_ownership() → server returns session key in "Moku-Client-Key" header
# 2. RequestSession.update_sk() stores key
# 3. All subsequent requests automatically include key
# 4. relinquish_ownership() invalidates key
```

**See**: `moku/session.py` lines 46-52 (now annotated with @CLAUDE)

---

## Integration with moku-models

This library works seamlessly with type-safe `moku-models` for deployment workflows:

### Pattern 1: Deploy from MokuConfig

```python
from moku_models import MokuConfig
from moku.instruments import MultiInstrument, Oscilloscope
import yaml

# Load type-safe config
config = MokuConfig.from_dict(yaml.safe_load(open('config.yaml')))

# Validate before deployment
errors = config.validate_routing()
if errors:
    raise ValueError(f"Invalid config: {errors}")

# Deploy to hardware using this library
moku = MultiInstrument(ip='192.168.1.100', platform_id=config.platform.slots)
for slot_num, slot_config in config.slots.items():
    moku.set_instrument(slot_num, Oscilloscope, **slot_config.settings)
moku.set_connections([c.model_dump() for c in config.routing])
```

### Pattern 2: Extract MokuConfig from Running Device

```python
from moku_models import MokuConfig, SlotConfig, MokuConnection, MOKU_LAB_PLATFORM

# Query live device using this library
moku = MultiInstrument(ip='192.168.1.100', platform_id=2)
instruments = moku.get_instruments()
connections = moku.get_connections()

# Create type-safe snapshot
config = MokuConfig(
    platform=MOKU_LAB_PLATFORM,
    slots={i+1: SlotConfig(instrument=inst) for i, inst in enumerate(instruments) if inst},
    routing=[MokuConnection(**c) for c in connections]
)

# Save for later
with open('snapshot.yaml', 'w') as f:
    yaml.dump(config.to_dict(), f)
```

---

## Usage with LLMs

### Recommended Context Loading

For AI assistants working with Moku devices:

1. **Start with Tier 1** (`llms.txt`) - ~900 tokens
   - Quick orientation
   - Identifies which Tier 2 sections are relevant

2. **Load Tier 2 as needed** (`CLAUDE.md`) - ~4,000 tokens
   - Deep dive on specific topics
   - Integration patterns
   - API reference

3. **Read annotated source** only when debugging
   - @CLAUDE comments point to important sections
   - Avoids reading irrelevant code

**Example prompt for AI**:
```
I'm working with Moku:Lab to deploy a CloudCompile instrument.
Please read llms.txt first, then the "Session Introspection" and
"Integration Patterns" sections of CLAUDE.md. I need to extract
the current running configuration and save it as YAML.
```

### What the Annotations Tell You

**`@CLAUDE:` at file top** - Overview of file's purpose, key APIs to look for
**`@CLAUDE:` in docstrings** - Return values, integration notes, caveats
**`@CLAUDE:` before code blocks** - Explanation of what the code does

---

## Documentation Files

| File | Purpose | Token Budget |
|------|---------|--------------|
| `README_LLM.md` | This file - explains the LLM-annotated fork | N/A |
| `README.md` | Original installation guide (human-readable) | N/A |
| `llms.txt` | Tier 1 AI docs (quick reference) | ~900 tokens |
| `CLAUDE.md` | Tier 2 AI docs (comprehensive guide) | ~4,000 tokens |
| Source files | Tier 3 (annotated with @CLAUDE comments) | Load as needed |

---

## Compatibility

**Python**: 3.10+
**Upstream version**: 4.0.3.1 (from PyPI)
**Platforms**: All Moku platforms (Go, Lab, Pro, Delta)

**Dependencies** (same as official library):
- requests
- pyserial

---

## Differences from Official Library

**Code**: Identical to moku 4.0.3.1 (only comments added)
**API**: 100% compatible (drop-in replacement)
**Performance**: No impact (annotations are comments)
**Maintenance**: This is a **snapshot fork** - does not track upstream updates

**To get upstream updates**: Reinstall official library from PyPI

---

## Use Cases

This annotated fork is ideal for:

- 🤖 **AI-assisted development** with Claude Code, GitHub Copilot, etc.
- 📖 **Learning the Moku API** through guided annotations
- 🔍 **Discovering undocumented features** (session introspection, persist_state)
- 🧪 **Experimental workflows** requiring deep API knowledge

**Not recommended for**:
- Production deployments (use official library from PyPI)
- Long-term projects (this fork won't track upstream updates)

---

## Contributing

This is an **experimental fork** created for AI-assisted Moku development.

**To contribute annotations**:
1. Add `@CLAUDE:` comments to source files explaining important APIs
2. Update `CLAUDE.md` with new discoveries or patterns
3. Keep `llms.txt` concise (< 1000 tokens)
4. Test that annotations are helpful for LLMs

**Annotation guidelines**:
- Point to line numbers for easy navigation
- Explain what the API returns (data structure)
- Note integration points with other libraries (e.g., moku-models)
- Highlight undocumented or underutilized features
- Keep comments concise but informative

---

## Credits

**Original library**: Liquid Instruments (https://liquidinstruments.com/)
**LLM annotations**: Created during session introspection research (2025-11-09)
**Base version**: moku 4.0.3.1 from PyPI

---

## License

This fork inherits the license of the original moku library.

**Original license**: See LICENSE.txt (from Liquid Instruments)
**Annotations**: MIT License (annotations only, not base library)

---

## Links

- **Official moku library**: https://pypi.org/project/moku/
- **Liquid Instruments API docs**: https://apis.liquidinstruments.com/
- **Moku hardware**: https://liquidinstruments.com/

---

**Last updated**: 2025-11-09
**Snapshot of**: moku 4.0.3.1 (official PyPI release)
**Annotations by**: Research session on Moku session introspection and state extraction
