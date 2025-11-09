# Handoff Prompt for New Claude Context

**Use this prompt in a new Claude Code or Claude Web session to review and integrate this LLM-annotated moku library**

---

## Copy/Paste This Prompt

```
I have an LLM-annotated fork of the Liquid Instruments moku Python library that I want to review and potentially integrate into a new repository.

CONTEXT:
This is a snapshot of the official moku library (v4.0.3.1 from PyPI) enhanced with:
- @CLAUDE annotations in key source files pointing to important APIs
- 3-tier AI-navigable documentation (llms.txt, CLAUDE.md, source with annotations)
- Comprehensive guides for session introspection and state extraction APIs
- Integration patterns with moku-models library

The directory is located at: /tmp/moku-llm-annotated/

OBJECTIVES:
1. Review the annotated library and documentation
2. Assess value of the annotations for AI-assisted development
3. Help create a plan to integrate this into my new repository (or use as standalone submodule)
4. Identify any improvements or additional annotations needed

TASKS:
Please help me with the following:

A. REVIEW THE ARTIFACTS
   - Read /tmp/moku-llm-annotated/README_LLM.md for overview
   - Read /tmp/moku-llm-annotated/llms.txt (Tier 1 docs, ~900 tokens)
   - Read /tmp/moku-llm-annotated/CLAUDE.md (Tier 2 docs, ~4000 tokens)
   - Examine @CLAUDE annotations in key source files:
     * moku/instruments/_mim.py (session introspection APIs)
     * moku/__init__.py (session management, persist_state)
     * moku/session.py (HTTP session keys)
     * moku/instruments/_cloudcompile.py (control registers)

B. ASSESS VALUE
   - Are the @CLAUDE annotations helpful for AI assistants?
   - Is the 3-tier documentation pattern effective for token efficiency?
   - Are there missing annotations or documentation gaps?
   - Would this be useful as a drop-in replacement for the official library?

C. INTEGRATION PLANNING
   - How should I structure my new repository to use this?
   - Should this be:
     a) A git submodule?
     b) Inlined in libs/ directory?
     c) Published as a separate package?
     d) Merged back into the official library (contribute upstream)?
   - What dependencies need to be configured?
   - How do I maintain sync with upstream moku library updates?

D. IMPROVEMENTS
   - What additional annotations would be valuable?
   - Are there other undocumented APIs worth highlighting?
   - Should we add more integration examples?
   - Are there better ways to structure the @CLAUDE comments?

Please provide:
1. Summary of what you found in the artifacts
2. Assessment of value/usefulness for AI-assisted development
3. Detailed integration plan with pros/cons of each approach
4. List of recommended improvements or additions
5. Next steps to move forward

Let me know if you need me to read any additional files or provide more context.
```

---

## Expected Outcome

The new Claude instance should:

1. **Review all artifacts** in `/tmp/moku-llm-annotated/`
2. **Assess value** of the LLM-annotation approach
3. **Propose integration strategy** for a new repository
4. **Recommend improvements** to annotations or documentation

---

## Additional Context to Provide (if asked)

### Background

This annotated fork was created during a research session investigating:
- How first-party Moku instruments can query running device configuration
- Session introspection APIs (`get_instruments()`, `get_connections()`, etc.)
- Graceful session handoffs using `persist_state=True` parameter
- Session key management for exclusive device access

### Key Discoveries

**Session Introspection APIs**:
- `MultiInstrument.get_instruments()` → Returns list of deployed instruments per slot
- `MultiInstrument.get_connections()` → Returns MCC routing configuration
- `MultiInstrument.get_frontend(channel)` → Returns input settings (impedance, coupling, attenuation)
- `MultiInstrument.get_output(channel)` → Returns output gain settings
- `MultiInstrument.get_dio(port)` → Returns DIO direction configuration (Go/Delta only)

**Session Handoffs**:
- `persist_state=True` on `claim_ownership()` enables server-side state retention
- Previous instrument deployments and routing are preserved across sessions
- Works across different Python processes and even different client machines
- Does NOT preserve frontend/output/DIO settings (device-level, not session-level)

**Session Keys**:
- Exclusive access token returned in `Moku-Client-Key` HTTP header
- Automatically injected into all subsequent requests
- Invalidated on `relinquish_ownership()`

### Integration Context

**Current environment**:
- Python 3.10+
- uv for package management
- Workspace-based development (may use workspace members)

**Existing libraries**:
- `moku-models` - Type-safe Pydantic models for Moku deployment configs (sibling library)
- Integration patterns already documented in CLAUDE.md

**Use cases**:
- CocotB simulation using Moku platform models
- Hardware deployment via first-party moku library
- YAML-based configuration management
- AI-assisted development with Claude Code

---

## Files to Examine

The new Claude instance should read these files in order:

1. **README_LLM.md** - Overview of the LLM-annotated fork
2. **llms.txt** - Tier 1 AI docs (~900 tokens, quick orientation)
3. **CLAUDE.md** - Tier 2 AI docs (~4000 tokens, comprehensive guide)
4. **moku/instruments/_mim.py** - KEY FILE with session introspection annotations
5. **moku/__init__.py** - Session management annotations (claim_ownership, persist_state)
6. **moku/session.py** - HTTP session key annotations
7. **moku/instruments/_cloudcompile.py** - Control register annotations

Optional (if time permits):
- **pyproject.toml** - Package configuration
- **README.md** - Original human-readable installation guide
- Other instrument files in `moku/instruments/` for completeness

---

## Integration Options to Evaluate

The new Claude instance should evaluate these approaches:

### Option 1: Git Submodule
**Pros**: Easy to update, separate version control, clean separation
**Cons**: Git submodule complexity, two-repo management

### Option 2: Inlined in libs/ Directory
**Pros**: Single repo, workspace integration, easy development
**Cons**: Manual upstream sync, larger repo size

### Option 3: Published as Separate Package
**Pros**: Pip-installable, versioned releases, wide distribution
**Cons**: Maintenance burden, PyPI publishing, upstream sync

### Option 4: Contribute Upstream
**Pros**: Benefits entire community, official support, no fork maintenance
**Cons**: Upstream may reject annotations, slower iteration

### Option 5: Hybrid Approach
**Pros**: Use official moku + separate annotation docs, no code fork
**Cons**: Annotations not in source, less convenient for LLMs

---

## Success Criteria

The new Claude instance successfully completes the handoff if it provides:

1. ✅ Comprehensive review of all documentation and annotations
2. ✅ Assessment of value for AI-assisted development
3. ✅ Detailed integration plan with clear pros/cons
4. ✅ List of recommended improvements
5. ✅ Next steps with specific action items

---

## Follow-Up Questions

The new Claude instance may ask:

- "What is your new repository's purpose and structure?"
- "Do you plan to publish this publicly or keep it private?"
- "Are you willing to contribute upstream to Liquid Instruments?"
- "How important is tracking upstream moku library updates?"
- "Do you have a moku-models repository already?"
- "What platforms (Go/Lab/Pro/Delta) do you primarily use?"

Be ready to answer these to help with integration planning.

---

## Example Use Case (to share if asked)

**Scenario**: Deploying a custom CloudCompile instrument and monitoring it with Oscilloscope

```python
from moku.instruments import MultiInstrument, CloudCompile
from moku_models import MokuConfig, SlotConfig, MokuConnection, MOKU_LAB_PLATFORM

# Deploy from type-safe config
config = MokuConfig(
    platform=MOKU_LAB_PLATFORM,
    slots={
        1: SlotConfig(instrument='Oscilloscope'),
        2: SlotConfig(instrument='CloudCompile', bitstream='custom.tar',
                      control_registers={0: 0xE0000000})
    },
    routing=[
        MokuConnection(source='IN1', destination='Slot2InA'),
        MokuConnection(source='Slot2OutA', destination='OUT1'),
        MokuConnection(source='Slot2OutB', destination='Slot1InA')  # Monitor on Osc
    ]
)

# Deploy to hardware using annotated moku library
moku = MultiInstrument(ip='192.168.1.100', platform_id=2)
# ... deployment code ...

# Later: Extract running config using annotated APIs
instruments = moku.get_instruments()  # @CLAUDE annotation helps LLM find this!
connections = moku.get_connections()

# Recreate MokuConfig from live device
snapshot = MokuConfig(
    platform=MOKU_LAB_PLATFORM,
    slots={i+1: SlotConfig(instrument=inst) for i, inst in enumerate(instruments) if inst},
    routing=[MokuConnection(**c) for c in connections]
)
```

The @CLAUDE annotations make it easy for an LLM to discover and use the introspection APIs.

---

**Ready to hand off!**

Copy the prompt above into a new Claude Code or Claude Web session to begin the review and integration planning process.
