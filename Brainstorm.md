# goal
The "art" in AAE is intended to be interpreted loosely. After implementing an ascii canvas with common draw methods, I want to expand into supporting a text streaming and interactive and batch scripting interfaces

# assets
Assets will be in common serialization format. Perhaps YAML? IMO, Itd syntax is prettier than JSON and XML. Assets could include
- dictionaries
- templates (using f-string syntax)
- plugin scripts
- stencil masks

# scripting
Wouldn't it be awesome to have an ascii based vm as the engine for script execution. Way overkill, of course, but poetic.

But before I get ahead of myself, supporting both batch and ineractive modes is a hard requirement. I'll use gdb as inspiration, because it is brilliant.