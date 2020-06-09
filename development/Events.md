If you don't need to access the Bukkit event (ex. setting the xp in the fish event) just make it a wildcard
ex
public void myEventListener(EnchantmentEvent<?> event) { }

For events with multiple possible events (like Swapped), make sure to use a wildcard and check which event it is.

Each event is in this format:
Name (ListenerType, Event)

Events:
- All:
    - Held (HELD, InventoryClickEvent/EntityPickupItemEvent)
    - Swapped (SWAPPED, InventoryClickEvent/PlayerDropItemEvent)
    - Enchanted (ENCHANT, EnchantmentApplyEvent)
    - Damaged (DAMAGE, EntityDamagedByEntityEvent)
    - Pre-Death (DEATH_BEFORE, EntityDamageByEntityEvent)
    - Post-Death (DEATH_AFTER, PlayerDeathEvent)
    - Potion Apply (POTION_APPLY, EntityPotionEffectEvent)
    - Potion Removed (POTION_REMOVE, EntityPotionEffectEvent)
- Pickaxe:
    - Block Break (BLOCK_BREAK, BlockBreakEvent)
    - Block Damage (BLOCK_DAMAGE, BlockDamageEvent)
- Armor:
    - Equip (EQUIP, ArmorEquipEvent)
    - Unequip (UNEQUIP, ArmorEquipEvent)
- Sword:
    - Damage Entity (ENTITY_DAMAGED, EntityDamagedByEntityEvent)
- Shield:
    - Block (SHEILD_BLOCK, EntityDamagedByEntityEvent)
- Fishing Rod:
    Catch (FISHING_ROD_CATCH, PlayerFishEvent)
- Trident:
    - Riptide (RIPTIDE, PlayerRiptideEvent)
    - Throw (TRIDENT_THROW, ProjectileLaunchEvent)
    - Hit (TRIDENT_HIT, ProjectileHitEvent)
- Bow:
    - Shoot (CROSSBOW_SHOOT, ProjectileLaunchEvent)
    - Hit (ARROW_HIT, ProjectileHitEvent)
- Crossbow:
    - Shoot (BOW_SHOOT, ProjectileLaunchEvent)
    - Hit (ARROW_HIT, ProjectileHitEvent)