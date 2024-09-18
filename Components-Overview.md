
# nil
* :active-skill  nil
* :boolean  nil
* :components-ns  nil
* :configs  nil
* :cursors  nil
* :default-font  nil
* :entity-effects  nil
* :enum  nil
* :file  nil
* :fps  nil
* :full-screen?  nil
* :gui-view  nil
* :height  nil
* :image  nil
* :int  nil
* :map  nil
* :map-optional  nil
* :maxrange  nil
* :nat-int  nil
* :npc-dead  nil
* :npc-idle  nil
* :npc-moving  nil
* :npc-sleeping  nil
* :number  nil
* :one-to-many  nil
* :one-to-one  nil
* :player-dead  nil
* :player-idle  nil
* :player-item-on-cursor  nil
* :player-moving  nil
* :pos  nil
* :pos-int  nil
* :qualified-keyword  nil
* :quality-scaling  nil
* :size  nil
* :some  nil
* :sound  nil
* :string  nil
* :stunned  nil
* :tag  nil
* :tile-size  nil
* :title  nil
* :val-max  nil
* :views  nil
* :width  nil
* :world-height  nil
* :world-view  nil
* :world-width  nil

# app
* :app/context  nil
* :app/lwjgl3  nil

# base
* :base/stat-effect  nil

# body
* :body/flying?  nil
* :body/height  nil
* :body/width  nil

# components.entity.shout
* :components.entity.shout/alert-friendlies-after-duration  nil

# components.screens.main-menu
* :components.screens.main-menu/sub-screen  nil

# components.screens.map-editor
* :components.screens.map-editor/sub-screen  nil

# components.screens.options-menu
* :components.screens.options-menu/sub-screen  nil

# components.screens.world
* :components.screens.world/sub-screen  nil

# context
* :context/assets  nil
* :context/config  nil
* :context/graphics  nil
* :context/screens  nil
* :context/tiled-map-renderer  nil
* :context/vis-ui  nil

# creature
* :creature/level  nil
* :creature/species  nil

# damage
* :damage/min-max  nil

# data
* :data/animation  nil
* :data/graphics  nil

# effect
* :effect/projectile  nil
* :effect/spawn  nil
* :effect/target-all  nil
* :effect/target-entity  nil

# effect.entity
* :effect.entity/convert  nil
* :effect.entity/damage  nil
* :effect.entity/hp -> :base/stat-effect nil
* :effect.entity/kill  nil
* :effect.entity/mana -> :base/stat-effect nil
* :effect.entity/melee-damage  nil
* :effect.entity/movement-speed -> :base/stat-effect nil
* :effect.entity/spiderweb  nil
* :effect.entity/stun  nil

# entity
* :entity/animation  nil
* :entity/body  nil
* :entity/clickable  nil
* :entity/delete-after-animation-stopped?  nil
* :entity/delete-after-duration  nil
* :entity/destroy-audiovisual  nil
* :entity/faction  nil
* :entity/id  nil
* :entity/image  nil
* :entity/inventory  nil
* :entity/line-render  nil
* :entity/modifiers  nil
* :entity/mouseover?  nil
* :entity/movement  nil
* :entity/player?  nil
* :entity/projectile-collision  nil
* :entity/skills  nil
* :entity/state  nil
* :entity/stats  nil
* :entity/string-effect  nil
* :entity/temp-modifier  nil
* :entity/uid  nil

# item
* :item/modifiers  nil
* :item/slot  nil

# modifier
* :modifier/armor-pierce  nil
* :modifier/armor-save  nil
* :modifier/attack-speed  nil
* :modifier/cast-speed  nil
* :modifier/damage-deal  nil
* :modifier/damage-receive  nil
* :modifier/hp  nil
* :modifier/mana  nil
* :modifier/movement-speed  nil
* :modifier/strength  nil

# op
* :op/inc  nil
* :op/max-inc -> :op/val-max nil
* :op/max-mult -> :op/val-max nil
* :op/mult  nil
* :op/val-inc -> :op/val-max nil
* :op/val-max  nil
* :op/val-mult -> :op/val-max nil

# projectile
* :projectile/max-range  nil
* :projectile/piercing?  nil
* :projectile/speed  nil

# properties
* :properties/app  nil
* :properties/audiovisuals  nil
* :properties/creatures  nil
* :properties/items  nil
* :properties/projectiles  nil
* :properties/skills  nil
* :properties/worlds  nil

# property
* :property/id  nil
* :property/pretty-name  nil

# screens
* :screens/main-menu -> :screens/stage-screen nil
* :screens/map-editor -> :screens/stage-screen nil
* :screens/options-menu -> :screens/stage-screen nil
* :screens/property-editor -> :screens/stage-screen nil
* :screens/stage-screen  nil
* :screens/world -> :screens/stage-screen nil

# skill
* :skill/action-time  nil
* :skill/action-time-modifier-key  nil
* :skill/cooldown  nil
* :skill/cost  nil
* :skill/effects  nil
* :skill/start-action-sound  nil

# stats
* :stats/aggro-range  nil
* :stats/armor-pierce  nil
* :stats/armor-save  nil
* :stats/attack-speed  nil
* :stats/cast-speed  nil
* :stats/hp  nil
* :stats/mana  nil
* :stats/movement-speed  nil
* :stats/reaction-time  nil
* :stats/strength  nil

# tx
* :tx/add-skill  nil
* :tx/add-text-effect  nil
* :tx/add-to-world  nil
* :tx/apply-modifiers  nil
* :tx/assoc  nil
* :tx/assoc-in  nil
* :tx/audiovisual  nil
* :tx/create  nil
* :tx/creature  nil
* :tx/cursor  nil
* :tx/destroy  nil
* :tx/dissoc  nil
* :tx/dissoc-in  nil
* :tx/effect  nil
* :tx/event  nil
* :tx/item  nil
* :tx/line-render  nil
* :tx/msg-to-player  nil
* :tx/pickup-item  nil
* :tx/player-modal  nil
* :tx/position-changed  nil
* :tx/projectile  nil
* :tx/remove-from-world  nil
* :tx/remove-item  nil
* :tx/remove-item-from-widget  nil
* :tx/remove-skill  nil
* :tx/reverse-modifiers  nil
* :tx/set-item  nil
* :tx/set-item-image-in-widget  nil
* :tx/set-movement  nil
* :tx/shout  nil
* :tx/sound  nil
* :tx/stack-item  nil
* :tx/update-in  nil

# tx.action-bar
* :tx.action-bar/add  nil
* :tx.action-bar/remove  nil

# tx.entity.stats
* :tx.entity.stats/pay-mana-cost  nil

# widgets
* :widgets/player-message  nil

# world
* :world/components  nil
* :world/content-grid  nil
* :world/ecs  nil
* :world/effect-handler  nil
* :world/explored-tile-corners  nil
* :world/generator  nil
* :world/grid  nil
* :world/map-size  nil
* :world/max-area-level  nil
* :world/player-creature  nil
* :world/raycaster  nil
* :world/spawn-rate  nil
* :world/tiled-map  nil
* :world/time  nil
* :world/widgets  nil
