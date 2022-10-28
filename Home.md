# Documentation Notes
- Class diagrams use asterisk * to note method arguments which are `VAR_IN_OUT`
- Table of contents apparently does not support inline underscores

# Design Notes
If a function block is intended to be controlled via HMI, a DUT should be created to contain:
- Configuration Variables
- Commands
- Status Information

A wrapper DUT should also be created to aggregate these data (see class diagram).
[![](https://mermaid.ink/img/pako:eNqFUtFqwjAU_ZVyH0eVJmps8jY3YQPFMd9GQTITXVmTSpKCXem_L6YqIs7lJSf3nHtywk0D61JIYLAuuLXPOd8arjKd6civ6Z6rXSFXL_PX6KHXO5-fSr3JtxGLOvCfWCmuRVAHdF--dNxV1qs7cIoS4l02NSemvSXogjUddViz9-njLHoz0trKyKV0Ltfbs8Fti5D2wmOyWMyieX0k0F8EvpOre9S151Tzz0KKq-qksvXZCmJQ0iieCz-r0J-B-5JKZsA8FNx8Z5Dp1ut45cplrdfAnKlkDNVOcCePowW24YX11R3XwBrYA8MJ6ROMMKLDAUUJxcMYamCIYl8mY4THKRmiJB21MfyUpbdI-oSmiA4IoQNE0Qinwe8jkN2lUuSuNPPj3zps7S8dr77Z)](https://mermaid.live/edit#pako:eNqFUtFqwjAU_ZVyH0eVJmps8jY3YQPFMd9GQTITXVmTSpKCXem_L6YqIs7lJSf3nHtywk0D61JIYLAuuLXPOd8arjKd6civ6Z6rXSFXL_PX6KHXO5-fSr3JtxGLOvCfWCmuRVAHdF--dNxV1qs7cIoS4l02NSemvSXogjUddViz9-njLHoz0trKyKV0Ltfbs8Fti5D2wmOyWMyieX0k0F8EvpOre9S151Tzz0KKq-qksvXZCmJQ0iieCz-r0J-B-5JKZsA8FNx8Z5Dp1ut45cplrdfAnKlkDNVOcCePowW24YX11R3XwBrYA8MJ6ROMMKLDAUUJxcMYamCIYl8mY4THKRmiJB21MfyUpbdI-oSmiA4IoQNE0Qinwe8jkN2lUuSuNPPj3zps7S8dr77Z)


Function blocks inheriting `FB_ComponentBase` will automatically include basic functions (including a `Reset` command)--see `ComponentBaseHMI` in `FB_ComponentBase`.  Similarly, inheriting `FB_PackML_BaseModule` will give you basic mode/state commands, etc. in `PackMLModuleBaseHMI`.

The idea is to give all components/PackML modules the same basic capabilities.  Component or Equipment Module-specific functions should be exposed through their own group of DUTs.  This pattern makes the development of User Controls on the HMI side much smoother.
