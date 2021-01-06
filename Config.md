**MoneyPouch supports three economies as of now:**
* [XP `xp`](#xp-xp)
* [Vault `vault`](#vault-vault)
* [LemonMobCoins `lemonmobcoins`](#lemonmobcoins-lemonmobcoins)

To view which economy a specific pouch is using, run /mp list in-game. 

![](https://i.imgur.com/o4O0nRo.png)

The prefix and suffix of the economy is shown in square brackets in the format [prefix/suffix].

## XP (`xp`)
### Example Pouch Configuration
```yaml
xp-1:
  name: "&2&lTier I XP Pouch &r&7(Right Click)"
  item: "ENDER_CHEST"
  pricerange:
    from: 10
    to: 100
  options:
    economytype: "xp"
  lore:
    - "&7Open this pouch to receive experience!"
```
### Prefix / Suffix
The configuration key for XP is `xp`, used to configure prefixes and suffixes.
```yaml
economy:
  ...
  xp:
    prefix: ""
    suffix: " XP"
```
## Vault (`vault`)
```yaml
vault-1:
  name: "&2&lTier I Money Pouch &r&7(Right Click)"
  item: "ENDER_CHEST"
  pricerange:
    from: 1000
    to: 10000
  options:
    economytype: "vault"
  lore:
    - "&7Open this pouch to receive money!"
```
### Prefix / Suffix
The configuration key for Vault is `vault`, used to configure prefixes and suffixes.
```yaml
economy:
  ...
  vault:
    prefix: "$"
    suffix: ""
```
## LemonMobCoins (`lemonmobcoins`)
```yaml
lemonmobcoins-1:
  name: "&2&lTier I LemonMobCoins Pouch &r&7(Right Click)"
  item: "ENDER_CHEST"
  pricerange:
    from: 100
    to: 1000
  options:
    economytype: "lemonmobcoins"
  lore:
    - "&7Open this pouch to receive mob coins!"
```
### Prefix / Suffix
The configuration key for LemonMobCoins is `lemonmobcoins`, used to configure prefixes and suffixes.
```yaml
economy:
  ...
  lemonmobcoins:
    prefix: ""
    suffix: " Mob Coins"
```