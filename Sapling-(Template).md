```yaml
    date: 09-25-15
    title: Dark Ephedra Sapling
    type: sapling
    texture: "cep_forester.png"
    shape: "cep_forester_flower.shape"
    coords:
        - 96 0 32 32
    creative-tab-name: building
    show-in-creative-tab: true
    hardness: 0.5
    resistance: 1
    level-required: 18
    fuel:
        enabled: true
        max-burn-time: 100
    light:
        emission: 0
        opacity: 0
        required:
            enabled: false
            min: 1
            max: 3
    fertilizer:
        enabled: true
        sources:
            bonemeal:
                amount: 5-6
            stone:
                amount: 1
    tree:
        min-height: 10
        height-variance: 3-6
        wood: iron_block
        leaves: grass
        fruit: tnt
        fruit-chance: 50
        hanging-fruit: emerald_ore
        hanging-fruit-chance: 15-25
        chance: 100
    break:
        enabled: true
        tools:
            none:
                experience: 10-15
                exhaustion-change: 5-10
                drops:
                    almura\tree\sapling:
                        amount: 1-2
                        data: 0
                        bonus:
                            enabled: false
                            amount: 1-5
                            chance: 10-15
    recipes:
        0:
            type: shaped
            amount: 1
            data: 0
            ingredients:
                - air air air
                - air stone air
                - air sand air
        1:
            type: shapeless
            amount: 1
            data: 0
            ingredients:            
                - air stone air
                - air sand air
        2:
            type: smelt
            amount: 2
            data: 0
            input: sand
            experience: 10
```