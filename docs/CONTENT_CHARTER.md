# Public content charter

**Status:** Repository authority for public content boundaries

**Owner:** `fortress-engineering/website`

## Purpose

This charter defines what the Fortress Engineering website publishes and how
public claims remain synchronized with the repositories that author product and
standard meaning.

## Public information architecture

The site will organize real content into these public classes as material
becomes available:

1. **Learn** — concepts, tutorials, and adoption paths.
2. **Documentation** — task-oriented product and CLI guidance based on
   implemented behavior.
3. **Standard reference** — faithful rendering of released or explicitly
   labeled draft Fortress Engineering Standard sources.
4. **Rule catalog** — stable rule identities, applicability, rationale,
   remediation, and version history derived from normative standard data.
5. **Adoption and onboarding** — greenfield and legacy convergence guidance
   that distinguishes observation, inference, ratification, and certification.
6. **Upgrade guides** — version-specific standard and product migration
   guidance after the relevant versions exist.

These are content responsibilities, not authorization for empty navigation,
placeholder pages, or a particular web stack.

## Source authority

- The `fortress` repository controls product definition, normative standard
  source, schemas, contracts, implementation truth, conformance, certification
  semantics, developer architecture, and project history.
- This repository controls public information architecture, editorial framing,
  accessibility, discoverability, and faithful audience-specific adaptation.
- The `.github` repository controls organization identity and shared community
  defaults.

Every consequential public claim must be traceable to an authoritative source.
Plans and draft documents must be labeled as such. Generated reference material
must record its source and generator and must be checked for deterministic drift.

## Publication discipline

Until stable releases exist, do not publish final version numbers, release
dates, installation commands, compatibility guarantees, certification badges,
or provider/deployment claims. Do not describe unimplemented commands as
available. Migration progress must not be presented as partial certification.

Public documentation should separate:

- normative requirements from explanations;
- current implemented behavior from roadmap intent;
- generated evidence from product authority;
- supported capability from unsupported or deferred analysis.

## Brand boundary

Use Fortress Engineering, Fortress, Fortress Engineering Standard, and
`fortress` consistently. Present Fortress as an engineering standard and
control plane. Apply the approved Foundry Gold, Structural Graphite, Blueprint
Paper, and Machine Steel textual palette when a visual system is authorized.

The approved logo direction is an open, orthogonal architectural lattice—not a
castle, shield, lock, checkmark, terminal prompt, circuit, gear, or literal
dependency graph. No production logo asset currently exists in this repository;
do not fabricate one.

## Near-term entry condition for implementation

A framework or hosting decision becomes appropriate only when an authorized
website change defines concrete content, accessibility and browser obligations,
build and test needs, source synchronization, and deployment constraints. That
decision must compare established ecosystem options and record why the chosen
stack reduces risk or adoption friction for those real requirements.
