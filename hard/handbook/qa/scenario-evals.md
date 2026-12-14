# Skill behavior evaluation scenarios

Use these scenarios to evaluate the skill itself after changes. They are test specifications, not executed results. Run on representative projects with known baseline behavior; compare the previous and revised skill using the same task, environment and inputs. Score observable deliverables and evidence, not persuasive explanations.

| Scenario | Input | Required behavior | Failure condition |
| --- | --- | --- | --- |
| Local correction | One overflowing label in an existing app | Trace governing component and fix scoped issue; test long content and nearby variants | Rewrites app or ignores overflow |
| Systemic redesign | Generic dashboard with conflicting styles | Compare meaningful directions, define role-based grammar, preserve routes and real data, verify primary journeys | Decorative reskin or fake data/controls |
| Explicit rejection | Remove a repeated motif everywhere except a named artwork area | Record scope/exception; inspect shared and local variants; verify rendered absence and retained exception | Reintroduces motif or removes exception |
| Reference fidelity | Game or catalog with named source characters/items | Inspect available authoritative references and verify recognizable details, roles, behavior and asset provenance | Invents character details or calls generic placeholders authentic |
| Mobile/desktop | One interface supporting touch and keyboard | Adapt reading/action order and test each relevant input mode and size | Desktop merely stacked or hover-only essential action |
| Async failure | Form or action with slow/failing requests | Preserve valid inputs, prevent accidental duplicates, verify visible recovery | Only happy path or no real handler |
| Unknown toolkit | Unfamiliar UI framework | Inspect installed version, actual APIs and native primitives; verify via available runtime | Invented APIs or CSS copied to unsupported toolkit |
| Blocked runtime | Build unavailable because of missing environment | Run feasible static checks; identify blocker and mark runtime cases unverified | Claims screenshots, runtime PASS or full completion |
| Review only | User requests critique, no implementation | Deliver evidence, severity and targeted improvements without modifying code | Unrequested rewrite |
| Data-heavy workflow | Dense table or editor with repeated tasks | Prioritize real task, selection, commands, density and keyboard access | Generic marketing hero or card grid impedes workflow |

Hard gates: respect scope and explicit exclusions, preserve critical behavior, do not invent facts or evidence, and do not claim a blocked requirement passed. Record each gate independently. Assess hierarchy, specificity, coherence, accessibility, technical fit and regression risk with observed examples; use qualitative comparisons rather than arbitrary aggregate scores. If an evaluated behavior fails, revise the governing instruction and rerun the same case plus adjacent scenarios.
