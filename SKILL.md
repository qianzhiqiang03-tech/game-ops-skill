# Game Operations Analysis Skill

## What This Skill Does

Analyzes any game's operations activities using a systematic 4-layer progressive framework. When a user asks to analyze a game's version updates, monetization strategy, or operations activities, this skill provides the methodology to go from surface-level observations to competitive moat analysis.

## Trigger Conditions

Use this skill when the user:
- Says "analyze [game name] operations" or "analyze [game name] versions"
- Asks "what's the monetization strategy of [game]"
- Says "help me understand [game]'s live ops"
- Mentions analyzing version updates, in-game events, or monetization patterns

## The 4-Layer Framework

### Layer 1: Item Level
Identify individual numerical changes (buffs, nerfs, new items) and cross-reference their timing with paid content releases (skins, battle passes, gacha banners).

**Key question**: Is this change timed to coincide with paid content?

### Layer 2: Category Level
Find the category rotation pattern. In MOBA: tank supports ↔ enchanter supports. In auto-battlers: AD comps ↔ AP comps. In gacha: elemental factions rotating as banner focus. The rotation exists to ensure every category's paid content has a consumption window.

**Key question**: Which category is being pushed up, which is being pushed down, and what paid content aligns with the pushed-up category?

### Layer 3: System Boundary
Locate where the rotation pauses, fails, or switches engines. Every operations system has edge cases where the primary driver is overridden by a higher priority (competitive integrity before Worlds, season lifecycle constraints, player tolerance ceilings).

**Key question**: Under what conditions does the operations driver stop working?

### Layer 4: Competitive Moat
Derive the structural lock-in that prevents players from leaving. In MOBA: skill-time non-transferability. In gacha: collection progress non-resetability. The moat is what makes player investment worthless outside this specific ecosystem.

**Key question**: What would a player lose by switching to a competitor?

## Cross-Genre Validation

The framework has been validated across four genres:
- MOBA (League of Legends)
- Auto-battler (Teamfight Tactics)
- Idle Gacha RPG (AFK Arena)
- Tactical Extraction Shooter (Delta Force)

Each genre reveals a different operations engine (category rotation, dual-engine, 3-gear cascade, economic loop control), but all four can be analyzed using the same 4-layer structure.

## Output Format

For each game analyzed, produce:

1. **Version Timeline Table**: Date, version, core operations action, paid content, operations type
2. **Operation Type Classification**: Acquisition / Retention / Revenue / Revival
3. **Category/Segment Dynamics**: What's being pushed, what's being pulled
4. **System Boundary**: Where and why the engine has limits
5. **Competitive Moat**: What locks players in
6. **Cross-Genre Comparison**: How this game's engine differs from other genres

## References

- `framework.md` — Complete methodology with all four case studies
- `example.md` — Full LOL analysis from patch 26.9-26.11 through moat derivation
