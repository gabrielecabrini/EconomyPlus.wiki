
# Index
1. [Commands](#commands)
2. [Placeholders](#placeholders)
3. [Config](#config)

---
## Commands:
* /economyplus
  * 1° Arg = <help/reload/debug/hologram/update/convert>
    * /ep hologram, creates a baltop Hologram. HolographicsDisplays is needed for this feature.
    * /ep update, downloads the latests version of the plugin in your server, if there is one.
    * /ep convert <UUID/NICKNAME>, changes the storage mode of the plugin in the database.
    * /ep exclude <NICKNAME>, exludes a player from the baltop.
  * Aliases:
    * /ep
  * Permissions:
    * economyplus.reload
    * economyplus.hologram
    * economyplus.update
* /eco - Used to give, set, take money from a users balance.
  * 1° Arg = <player>
  * 2° Arg = <set/give/take>
  * 3° Arg = <money amount>
  * Permissions:
    * economyplus.eco.set
    * economyplus.eco.give
    * economyplus.eco.take
* /bal - Used to view your or someone else's balance.
  * 1° Arg = <player> (if you want to se another player's balance)
  * Aliases:
    * /balance
    * /money
  * Permissions:
    * economyplus.balance
    * economyplus.balance.others (to see other people's balance)
* /baltop - Used to view the baltop.
  * 1° Arg = <page number>
  * Permissions:
    * economyplus.baltop
* /pay - Used to give money to another player, taking them away from the executer's balance.
  * 1° Arg = <player>
  * 2° Arg = <money>
  * Permissions:
    * economyplus.pay
* /bank - used to deposit and withdraw money into and from a bank.
  * 1° Arg = <withdraw/deposit/admin>
  * 2°Arg = <set/get>
  * 3°Arg = <player>
  * 4° Arg = <money>
  * Permissions:
    * economyplus.bank.withdraw
    * economyplus.bank.deposit
    * economyplus.bank.admin
  * Examples:
    * /bank withdraw 1000
    * /bank deposit 1000
    * /bank admin set _ItsWagPvP 1000
---
## Placeholders
To use this you **must** have either [PlaceholderApi] or [MVdWPlaceholderAPI] and a plugin that support's them.

 * %economyplus_money% - Shows money (Not Formatted).
   * Example: 10000000.00
 * %economyplus_money_formatted% - Shows formatted money.
   * Example: 1M
 * %economyplus_bank% - Shows money in bank (Not Formatted).
 * %economyplus_bank_formatted% - Shows formatted money in bank.
---
## Config
This is the entire "config.yml" in the EconomyPlus folder. It will always be updated everytime a new version of the plugin comes out:  
[Link][configlink]
---

[PlaceholderApi]: <https://www.spigotmc.org/resources/placeholderapi.6245/>
[MVdWPlaceholderAPI]: <https://www.spigotmc.org/resources/mvdwplaceholderapi.11182/>
[configlink]: <https://github.com/ItsWagPvP/EconomyPlus/blob/master/src/main/resources/config.yml>
