# Knowledge Base - Map of Content

Central navigation hub for the coffee roasting knowledge base.

---

## Quick Links

### Before You Roast
- [[density]] - Altitude → charge temperature
- [[moisture]] - How moisture affects the roast
- [[processing]] - Washed vs Natural vs Honey

### During the Roast
- [[ror-management]] - Rate of Rise principles
- [[development]] - Development time & ratio
- [[batch-sizes]] - 50g vs 100g vs 200g parameters

### Targeting Flavors
- [[stone-fruit]] - Achieving peach, apricot, plum
- *More flavor targets coming as the community roasts*

### Equipment
- [[batch-sizes]] - ROEST batch parameters
- [[interface-controls]] - ROEST keyboard shortcuts
- [[reference-profiles]] - Profiles from the library

### Origins
- *Community-contributed origin knowledge goes here*
- See `origins/_template.md` for how to contribute

---

## The Feedback Loop

```mermaid
graph LR
    A[Create Profile] --> B[Roast]
    B --> C[Cup & Score]
    C --> D[Log Results]
    D --> E[Update Knowledge]
    E --> A
```

See: [[feedback-tracker]] for pending feedback

---

## How This Works

1. **Before roasting**: Check relevant [[density]], [[moisture]], [[processing]] notes
2. **Use `/roast-profile`**: Claude consults this knowledge automatically
3. **After cupping**: Use `/log-roast` to capture feedback
4. **Knowledge grows**: Results update these files

---

## File Index

### Principles
| File | Topic |
|------|-------|
| [[ror-management]] | Rate of Rise theory |
| [[development]] | Development time & DTR |

### Variables
| File | Topic |
|------|-------|
| [[density]] | Altitude → density → charge temp |
| [[moisture]] | Moisture content impact |
| [[processing]] | Process method adjustments |

### Equipment (ROEST)
| File | Topic |
|------|-------|
| [[batch-sizes]] | 50g, 100g, 200g parameters |
| [[interface-controls]] | UI shortcuts & controls |
| [[reference-profiles]] | Library profile analysis |

### Flavor Targets
| File | Topic |
|------|-------|
| [[stone-fruit]] | Peach, apricot, plum notes |

### Origins
| File | Topic |
|------|-------|
| *Community contributions welcome!* | See `_template.md` |

### Tracking
| File | Topic |
|------|-------|
| [[feedback-tracker]] | Pending feedback & scores |

---

*Use Obsidian's graph view to see how concepts connect!*
