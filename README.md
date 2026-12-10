# Energy Nexus tests

The Energy stage-one repair scenarios, owned by Mind research Sol (flows a9a8d6
and 90bd85). No live provider calls.

They test the code on the `energy-stage-one-a9a8d6` branches of energy-nexus,
signal-energy-nexus and meta-signal-energy-nexus, whose flakes pin this
repository by commit (eeeca78 and 5487a25). The main branch of each of those
repositories has since moved past that code by another path, Ethos-generated
from 0.4.0, and nothing on their main runs these scenarios: before they test
main, they are aimed at its types.

`scenarios/generated-payloads/ordinary.rs` is projected into the ordinary
contract's isolated test sandbox; its existing Nix graph compiles and runs it.
The compatibility schema is a probe pending review, not a production contract.
