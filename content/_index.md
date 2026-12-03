---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: 'My Research'
      subtitle: ''
      text: |-
        My research focuses primarily on Hawaiian Lepidoptera, one of the most diverse yet least-studied parts of the islands’ native fauna. Though I’m primarily a moth guy, I’m excited to learn about any and all areas of natural history. I’m always glad to hear from collaborators, land managers, and fellow bug nerds. Please reach out!

        **Discovering and describing diversity.** Upwards of 50% of Hawaiian moths remain undescribed, and we can’t protect what we don’t know exists. Using morphology, DNA barcoding, and genome-scale phylogenetics, I study how various moth lineages have diversified and evolved highly specialized host-plant relationships across the islands.

        **Documenting declines and extinction.** Many native moths are known only from a handful of specimens collected over a century ago. By revisiting historical localities and combining both museum and modern field records, I track which species are still around, which ones are most vulnerable, and which are likely gone for good – a vital baseline needed for all future conservation work.

        **Protecting agriculture and native ecosystems.** I develop identification tools for invasive and agricultural pests, including USDA identification resources for pest Tortricidae and Hawaiian Noctuidae, and I publish annual reports of newly introduced Lepidoptera in Hawaiʻi.
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: markdown
    content:
      title: Recent Publications
      subtitle: ''
      text: |-
        **Austin, K.A.**, Rubinoff, D. 2026. Ten new species and a century-old rediscovery: Taxonomic and conservation updates for Hawaiian leaf-roller moths (Lepidoptera: Tortricidae). *Zootaxa*, 5911(3): 301–329.

        **Austin, K.A.**, Rubinoff, D. 2026. The giant, the flightless, and the iridescent: seven new endemic genera of Hawaiian leaf-roller moths (Lepidoptera: Tortricidae). *Zootaxa*, 5757(3): 201–250. [https://doi.org/10.11646/zootaxa.5757.3.1](https://doi.org/10.11646/zootaxa.5757.3.1)

        **Austin, K.A.**, Rubinoff, D. 2026. New records of introduced Lepidoptera in the Hawaiian Islands for the year 2025. *Bishop Museum Occasional Papers*, 175: 3–8.

        **Austin, K.A.** 2026. Noctuidae of Hawaiʻi. Identification Technology Program (ITP), USDA/APHIS/PPQ/CPHST, Fort Collins, CO. [https://idtools.net/tools/2124](https://idtools.net/tools/2124)

        Paynter-Tavares, S., **Austin, K.A.**, Doorenweerd, C., Rubinoff, D. 2026. Two new single-island endemic species of *Haliophyle* Warren (Lepidoptera: Noctuidae) from Molokaʻi and Oʻahu.
