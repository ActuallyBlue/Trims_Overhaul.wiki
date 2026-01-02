# **Trims Overhaul Wikipedia**

This *datapack* gives every trim unique powers, but picking up a template is used to unlock its corresponding objective which you'll need to be the first to complete in order to obtain ownership over it which also gives you usable true templates to put on your armor, where you'll then be able to use its powers. All with a custom menu to help players in their journey, or various server settings to customize the pack to almost perfectly fit into your server.

<br>

If you have any suggestions or questions, then feel free to let me (blue) know in the [Discord](https://discord.gg/TsC8AnaZeV).

Most of the written information is assuming it's a normal world with default settings, and the player is in survival - but the pack still has a lot of compatibility for most cases.\
If something isn't working, try testing it out in survival, or confirm that basic things like the main menu work. Ask for help in the [Discord](https://discord.gg/TsC8AnaZeV) whenever you're having trouble.

---

## **[Ownership & Templates](https://github.com/ActuallyBlue/Trims_Overhaul/wiki/1.-Ownership-&-Templates)**
> Explains the ownership system (how you obtain trims and use their abilities), alongside the various systems in place to protect templates like why templates are always cleared from player inventories.
<br>

## **[Vanilla & Custom Materials](https://github.com/ActuallyBlue/Trims_Overhaul/wiki/2.-Vanilla-&-Custom-Materials)**
> A full list of every vanilla and custom material, alongside their exact effects, synergy, and extra notes and comparisons to help you understand attributes. This includes an explanation of the Dragon Egg, which has a unique and powerful effect(s).
<br>

## **[Menu & Settings](https://github.com/ActuallyBlue/Trims_Overhaul/wiki/3.-Menus-&-Settings)**
> The main menu, which gives access to various menus to help the user, or personal settings to modify their active trim.\
> Two of the main menus are [Settings] and [Owners], which can display and explain all the settings in the pack, or reveal who currently owns what trims
<br>

## **[Abilities, Quests, and Tasks](https://github.com/ActuallyBlue/Trims_Overhaul/wiki/4.-Abilities,-Quests,-and-Tasks.)**
> A large list of every single trim, alongside their abilities with extra details that aren't available in-game.\
> There is also a "progression" dropdown at the bottom of each trim which states how you obtain the template in vanilla, its task, and all the information about its quest
<br>

## **[Frequently Asked Questsions](https://github.com/ActuallyBlue/Trims_Overhaul/wiki/5.-Frequently-Asked-Questions)**
> Some questions that are commonly asked, even if they fit well into any of the other pages, including the exact uses of the resource pack.
<br>

## **[Administration & Testing](https://github.com/ActuallyBlue/Trims_Overhaul/wiki/6.-Administration-&-Testing)**
> Multiple hidden options and extra commands to help out admins in managing servers, such as unique debug settings, bypassing some restraints, changing difficult task values, managing trim ownership, etc.

<br>
<br>
<br>
<br>


<details><summary> Old Modrinth Page </summary>

> NOTE: This is here just to be here, incase it might answer some random question. A lot of this information is outdated, so tread carefully if you read through it.

 **Tasks**\
Finding trims through normal methods will unlock their corresponding task, but clear the vanilla template. Completing its task will give the player ownership over the trim alongside the 4 templates which won't be cleared, preventing other players from doing the task. Anyone can check whether or not a task has been completed by either checking advancements or the owner list.

 **Ownership**\
Players permanently keep their ownership status over a trim until killed by or transferred to another player, and there is no limit to how many a player can own at once. Owning a trim lets them hold the templates and use the trim's powers when worn, with multiple systems in place to make sure the owner keeps the trims. If another player manages to get the armor despite not being the owner, then there'll be a faint particle trail in the direction of the owner if they're online

 **Trims**\
Instead of trims just being cosmetic, they now empower their owner when worn in a full set, usually giving simple things like potion effects/immunity, particles, and a simple ability that relies on specific conditions. Every trim has a material it's "extra compatible" with which will improve the set bonus of the material, except for the 9 custom materials which will instead "empower" their trim.

 **Materials**\
Every vanilla material except for amethyst will give a small, stackable bonus to one of the player's attributes (Speed, Damage, Health, etc), which get stronger when worn in a full set, possibly being further improved when used with the trim it's more compatible with.
This datapack also adds 9 (Technically 10) custom materials, which instead of giving small bonuses per piece, they'll empower it's corresponding trim when used together.


<details><summary> Resource Pack </summary>
  The resource pack isn't *needed*, but it is recommended for when players get empowered trims, otherwise some armor and death messages won't display properly. It also fixes Z-Fighting for trims.

<br>

  If you want a direct download link to use in your server, feel free to use this link for 3.1.2:\
https://cdn.modrinth.com/data/5Ctqqnuc/versions/1lYWXttJ/trims_overhaul-RP-v3.1.2.zip
<br>
You can also ask for an updated one if you don't know how to get it from Modrinth directly.
</details>

 Commands\
Any player can run `/trigger TrimCMDs.BLUE` whenever they want to open up a menu of multiple options, such as removing the trim from your armor, transferring ownership, viewing owners, etc.
<details><summary> Menu Options </summary>

<details><summary> [Abilities] </summary>
  Ever been abandonded by your friend since you're constantly blinding them with that really cool Silence trim? No..? Great cause I have(n't) and you could, so now you can run this wonderful command if you want to completely toggle all effects of your trim as if you didn't even have it equipped, possibly with another command in the future to directly trust certain players instead of disabling your trim entirely.
</details>

<details><summary> [Owners] </summary>
  Ever thought about getting that really cool Tide trim but you looked at the advancements page and realized its highlighted yellow (Meaning the advancement is completed, aka the task has already been completed), and you want to know who to hunt down for the rest of your life so you can get it if they're using it? Great, cause now you can run this command to get a list of every trim, alongside the name of its owner even if they aren't even online. The [Owned] option will just show you your own trims
</details>

<details><summary> [Un-Trim] </summary>
  Lets say you completed another task, but you already have a trim on your really cool fully enchanted armor. Oh no, applying a new trim will delete the current one! Fret not, for as for typing this command will instantly remove the trims (and its materials) from your armor, safely giving back all 4 templates and materials, EVEN IF YOU AREN'T THE OWNER. This command will however not give back materials that are added by other mods or datapacks, but depending on how it was added and the version, it could still give back the templates. This command also has a cooldown just to prevent potential lag due to how vanilla materials are named.
</details>

<details><summary> [Settings] </summary>
  Ingame, there are dozens of functions you can use to modify parts of the datapack if you felt like it, like task status (everyone can do, nobody can do, only owner can do), per-trim usage (if the datapack will detect them wearing it), the modified keep inventory, one-trim-per-player, template requirement, etc. You can get a book to give you more information by typing /function blue:tr/settings/guide, or pressing [Settings] in /trigger TrimCMDs.BLUE to view the current non-default server settings.
</details>

<details><summary> [Transfer] </summary>
  If you completed a task but you want someone else to use the trim (Or possibly progress the task if manually re-enabled by an admin), you can run this command to gain a harmless book. Hitting a player with this book will then mark them as your target for whatever trim you choose to transfer, selected by clicking on text within the book itself. After you click confirm on the confirmation message, it'll either safely transfer the ownership and the 4 templates from your first hotbar slot to the target's first hotbar slot if empty, or instantly take the trim off your armor and apply it to the targets armor if it isn't already trimmed. If neither of these conditions are met, then the ownership transfer will automatically cancel.
</details>

<details><summary> [Info] </summary>
  Can't bother opening this page or remembering what you were told upon completing the task? Fear no more! This option will give you a few numbers to click on which correspond to the order you've received messages for the trim you currently have equipped, [1] being completion, and [2] being empowerment if it has one and you've seen it. A certain adventurous trim has more numbers.
</details>

The [HELP] option just gives information about the option when it's hovered, incase the player doesn't know about this page.

</details>
</details>
