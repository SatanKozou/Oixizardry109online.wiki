# DB設計メモ

## アイテムマスター
`CREATE TABLE items (
    scenario_id VARCHAR(50) REFERENCES scenarios(scenario_id),
    item_id INT NOT NULL,
    real_name VARCHAR(100) NOT NULL,  -- カティノのつえ、むらまさ
    fake_name VARCHAR(100) NOT NULL,  -- つえ、ぶき（未鑑定名）
    buy_price INT NOT NULL DEFAULT 0,
    is_cursed BOOLEAN NOT NULL DEFAULT FALSE,
    -- 装備制限や効果（攻撃力、AC修正、呪文効果など）もJSONBで柔軟に持たせる
    -- 例: {"required_classes": ["samurai", "ninja"], "ac_modifier": -3, "attack_dice": "1d10+5"}
    properties JSONB NOT NULL DEFAULT '{}'::jsonb,
    PRIMARY KEY (scenario_id, item_id) -- 複合主キー
);`
* 使用時の呪文spell_effectや壊れる確率broken_ratio=100%


## 呪文
`CREATE TABLE spells (
    scenario_id VARCHAR(50) REFERENCES scenarios(scenario_id),
    spell_id INT NOT NULL,
    spell_name VARCHAR(50) NOT NULL,  -- ハラニト、ティルトウェイト
    spell_type VARCHAR(20) NOT NULL,  -- 'mage' (魔術師), 'priest' (僧侶)
    spell_level INT NOT NULL,         -- 1〜7
    -- 効果属性や威力
    -- 例: {"target": "group", "effect": "damage", "dice": "10d6", "status_inflict": "poison"}
    effect_data JSONB NOT NULL DEFAULT '{}'::jsonb,
    PRIMARY KEY (scenario_id, spell_id)
);`