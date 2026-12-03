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
        about: 'About Me'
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
        **Austin, K.A.**, Rubinoff, D. 2026. Ten new species and a century-old rediscovery: Taxonomic and conservation updates for Hawaiian leaf-roller moths (Lepidoptera: Tortricidae). *Zootaxa*, 5911(3): 301–329. [https://doi.org/10.11646/zootaxa.5911.3.1](https://doi.org/10.11646/zootaxa.5911.3.1)

        **Austin, K.A.**, Rubinoff, D. 2026. The giant, the flightless, and the iridescent: seven new endemic genera of Hawaiian leaf-roller moths (Lepidoptera: Tortricidae). *Zootaxa*, 5757(3): 201–250. [https://doi.org/10.11646/zootaxa.5757.3.1](https://doi.org/10.11646/zootaxa.5757.3.1)

        **Austin, K.A.**, Rubinoff, D. 2026. New records of introduced Lepidoptera in the Hawaiian Islands for the year 2025. *Bishop Museum Occasional Papers*, 175: 3–8.

        **Austin, K.A.** 2026. Noctuidae of Hawaiʻi. Identification Technology Program (ITP), USDA/APHIS/PPQ/CPHST, Fort Collins, CO. [https://idtools.net/tools/2124](https://idtools.net/tools/2124)

        Paynter-Tavares, S., **Austin, K.A.**, Doorenweerd, C., Rubinoff, D. 2026. Two new single-island endemic species of *Haliophyle* Warren (Lepidoptera: Noctuidae) from Molokaʻi and Oʻahu. *Proceedings of the Hawaiian Entomological Society*, 58: 5–16.

        Doorenweerd, C., **Austin, K.A.**, Montgomery, S.L., Rubinoff, D. 2026. The vanishing relatives of a notorious global pest may hold the key to its control (Lepidoptera: Plutellidae: *Plutella*). *The Journal of the Lepidopterists’ Society*, 80(3): 147–164.

        **Austin, K.A.**, Rubinoff, D. 2025. Two colonizations and the misidentification of a global pest: a review of *Crocidosema* (Lepidoptera: Tortricidae) in Hawaiʻi. *Annals of the Entomological Society of America*, 118(4): 290–302. [https://doi.org/10.1093/aesa/saaf015](https://doi.org/10.1093/aesa/saaf015)

        **Austin, K.A.**, Rubinoff, D. 2025. New records of introduced Lepidoptera in the Hawaiian Islands for the year 2024. *Bishop Museum Occasional Papers*, 163: 3–10.

        **Austin, K.A.**, Rubinoff, D. 2025. Phylogenetics confirms a unique instance of endemicity in a polyphagous Hawaiian moth pest and uncovers a remarkable new species. *Pacific Science*, 78(2): 1–19. [https://doi.org/10.2984/78.2.1](https://doi.org/10.2984/78.2.1)

        **Austin, K.A.**, Gilligan, T.M., Epstein, M.E. 2025. Tortricid ID: Tortricids of agricultural importance to the United States (Lepidoptera: Tortricidae). Identification Technology Program (ITP), USDA/APHIS/PPQ/CPHST, Fort Collins, CO. [https://idtools.net/tools/1069](https://idtools.net/tools/1069)
    design:
      columns: '1'
  - block: markdown
    id: talks
    content:
      title: Presentations & Workshops
      subtitle: ''
      text: |-
        **Austin, K.A.**, San Jose, M., Doorenweerd, C., Rubinoff, D. “Hawaiʻi’s most overlooked radiation? A molecular phylogeny of the ʻōhiʻa leaf-roller moths (Lepidoptera: Tortricidae: *Eccoptocera*).” 74th Meeting of the Lepidopterists’ Society; June 24–28, 2026; Pittsburgh, PA.

        **Co-Instructor** (with Dr. Camiel Doorenweerd): “Hawaiian Moth Identification Workshop.” Pacific Entomological and Botanical Meeting; December 5, 2025; Honolulu, HI.

        **Austin, K.A.**, San Jose, M., Doorenweerd, C., Rubinoff, D. “Hawaiʻi’s most overlooked radiation? A molecular phylogeny of the ʻōhiʻa leaf-roller moths (Lepidoptera: Tortricidae: *Eccoptocera*).” Pacific Entomological and Botanical Meeting; December 3–5, 2025; Honolulu, HI.

        **Austin, K.A.**, Rubinoff, D. “What to do when the baseline is a single specimen: Extinctions and rediscoveries of Hawaiian Lepidoptera.” Entomological Society of America Annual Meeting; November 9–12, 2025; Portland, OR.

        **Austin, K.A.** “Spines, hooks, scales, and pockets: The wonderful, wacky world of moth genitalia.” NerdNite Honolulu; October 7, 2025; Honolulu, HI.

        **Austin, K.A.**, San Jose, M., Doorenweerd, C., Rubinoff, D. “Phylogenetics of *Spheterista* (Tortricidae: Tortricinae: Archipini): leaf-rolling, fruit-feeding, stem-boring, and 100 other ways to make a living in Hawaiian rainforests.” 73rd Meeting of the Lepidopterists’ Society; July 30–August 3, 2025; Sierra Vista, AZ.

        **Austin, K.A.**, Rubinoff, D. “Towards a conservation assessment of the endemic Hawaiian butterflies and moths.” 31st Annual Hawaiʻi Conservation Conference; July 30–August 1, 2024; Honolulu, HI.

        **Austin, K.A.**, Rubinoff, D. “Towards a conservation assessment of the endemic Hawaiian Lepidoptera.” 72nd Meeting of the Lepidopterists’ Society; July 13–18, 2024; Ithaca, NY.

        **Austin, K.A.**, Rubinoff, D. “Tortricidae: the most successful family of terrestrial animal life in Hawaiʻi?” Pacific Entomological and Botanical Meeting; December 6–8, 2023; Honolulu, HI.

        **Austin, K.A.**, Rubinoff, D. “Tortricidae: the most successful family of terrestrial animal life in Hawaiʻi?” 23rd European Congress of Lepidopterology & 11th Forum Herbulot; September 25–29, 2023; Orléans, France.

        **Austin, K.A.** “Extinct or not? Recent rediscoveries of native Hawaiian moths.” Hawaiian Entomological Society Student and Early Career Researcher Symposium; March 11, 2022; Honolulu, HI.

        **Co-Instructor** (with Dr. Jason Dombroskie): “Microlepidoptera: Collection, Preparation, Dissection, Identification, and Natural History.” Eagle Hill Institute; August 4–10, 2019; Steuben, ME.

        **Austin, K.A.**, Dombroskie, J.J. “Systematics and biogeography of Caribbean Archipini (Lepidoptera: Tortricidae).” The Lepidopterists’ Society 68th Annual Meeting; July 9–12, 2019; Davis, CA.

        **Austin, K.A.**, Dombroskie, J.J. “A novel sexual coupling mechanism in *Claduncaria* (Tortricidae: Tortricinae: Archipini).” North American Microlepidopterists’ 4th Annual Meeting; July 8, 2019; San Francisco, CA.
    design:
      columns: '1'
  - block: cta-card
    demo: true # Only display this section in the HugoBlox Kit demo site
    content:
      title: Build your own academic website like this
      text: |-
        This site is generated by HugoBlox Kit - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

        <a class="github-button" href="https://github.com/HugoBlox/kit" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/kit on GitHub">Star</a>

        Easily build anything with blocks - no-code required!

        From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
      button:
        text: Get Started
        url: https://hugoblox.com/templates/
    design:
      card:
        # Card background color (CSS class)
        css_class: 'bg-gradient-to-br from-primary-500 via-primary-600 to-secondary-600 text-white shadow-2xl'
        css_style: ''
---
