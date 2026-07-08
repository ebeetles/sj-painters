# Design Spec — SJ Painters

## Thesis
Jorge runs a full-service painting company — interior, exterior, remodeling — with a "concierge" approach: they move furniture, protect floors, paint, and clean up. The customer just sits back. This is the differentiator. Most painting sites sell color swatches; this one sells **zero stress.** The page should feel like a freshly painted room — clean, bright, satisfying. The vibe is professional but warm, bilingual (English/Spanish), and built on the Jorge guarantee: "You just relax."

Single audience: San Jose/Bay Area homeowner who's been meaning to paint but dreads the mess.
Single job: Request a quote or call Jorge.

## Design Tokens

### Color
| Name | Hex | Role |
|------|-----|------|
| Canvas | `#FAF8F5` | Primary background — warm white, like fresh primer |
| Trim | `#F0EDE8` | Section surfaces |
| Roller | `#2B6B4E` | Primary accent — deep green, fresh paint energy |
| Accent | `#D4A853` | Secondary accent — warm gold, premium feel |
| Ink | `#1A1A1A` | Primary text |
| Stone | `#6B6B6B` | Secondary text |

Deep green + warm gold = quality. Not corporate blue — these colors say "we paint homes that people live in."

### Type
| Role | Face | Notes |
|------|------|-------|
| Display | **Playfair Display** (600/700) | Elegant serif for headlines — the "after" photo of typography |
| Body | **Source Sans Pro** (400/600) | Clean, friendly, excellent Spanish character support |
| Utility | **DM Mono** | Phone, address, quote badges |

Playfair for Spanish too — the serif carries equally well in "Transforma tu espacio."

### Layout
Single column. Hero: a beautifully painted room (interior) or house exterior. "Concierge painting — you just relax." → Services breakdown → "How it works" (3 steps: consult → prep → paint) → Jorge's promise → Call/quote CTA. Sticky bottom bar with phone.

```
┌──────────────────────────┐
│ SJ PAINTERS   📞        │
├──────────────────────────┤
│ [Hero: beautiful painted │
│  room / house facade]    │
│                           │
│ Concierge Painting        │
│ You just relax.           │
│ ▶ English · Español      │
├──────────────────────────┤
│ Interior  ·  Exterior    │
│ · Remodeling             │
│ · Repairs                │
│                          │
│ We move furniture.        │
│ We protect floors.        │
│ We clean up.              │
│ You just relax.           │
├──────────────────────────┤
│ ★★★★★ "Best paint job    │
│ we've ever had"          │
│                          │
│ ★★★★★ "Jorge's team is   │
│ incredible"              │
├──────────────────────────┤
│ Free estimate             │
│ 📞 (408) 770-7109         │
├──────────────────────────┤
│ [STICKY: GET A QUOTE → ] │
└──────────────────────────┘
```

## Content
- **Business:** SJ Painters
- **Owner:** Jorge
- **Phone:** (408) 770-7109
- **Email:** jorgelopez0701@hotmail.com
- **Location:** San Jose, CA (serves entire Bay Area)
- **Services:** Interior painting, exterior painting, remodeling, structural repairs, concierge service (furniture moving, floor protection, cleanup)
- **Claims:** Licensed, insured, bilingual (English/Spanish)
- **Tone:** Warm, confident, professional. "Transform your space without lifting a finger."
- **Unsplash keywords:** freshly painted room, interior painting, paint roller, house exterior painted, home renovation
