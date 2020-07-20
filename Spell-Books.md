### Spell Books and Spell probability.
First off you have to know what spells the mob casts.  LSD has a spell book, but keep in mind that it only lists Debuffs.  It does not have offensive spells.  Just do a Control+F to find the spells.  You will also need the spell ID, which is to the right of the spell name.  You can find it here: [LSD Spell Book](https://docs.google.com/spreadsheets/d/1qQBNdNneoLIv66WUMFAScfvVpJhNpbTZ9Tn526o2vKg/edit#gid=61737657)


For finding the offensive spells, currently you will have to spend time searching through pcaps to find them (hopefully soon there will be an offensive list).  Best way is to search for the creature name, and just hitting F3 through the pcap noting what spells the creature casts.  Its tedious, but the only way to find out.

Once you know the spells and spell IDs, (if you need to find the spell ID, you can find them here: [Spell IDs](https://github.com/harliq/AceWiki/blob/master/spell_IDs/spelldump.txt))

Once you have all of that information, next thing is to figure out the probability of the spells.  This is pretty much a guess, although watching videos may help.  Once you have a general idea of the probability (ie percent), here is how you write the percent.  If a spell is cast 8% of the time, you will say the probability is 2.08%.  For example if you have a creature that cast Incantation of Frost Bolt 10% of the time, the SQL would be the following:
```
INSERT INTO `weenie_properties_spell_book` (`object_Id`, `spell`, `probability`)
VALUES (165008,  4447,    2.1)  /* Incantation of Frost Bolt */
```

Now lets say the creature also casts Incantation of Frost Arc 4% of the time.   Then the SQL would look like this:
```
INSERT INTO `weenie_properties_spell_book` (`object_Id`, `spell`, `probability`)
VALUES (165008,  4447,    2.1)  /* Incantation of Frost Bolt */
     , (165008,  2125,   2.04)  /* Incantation of Frost Arc */
```

Note, you can only go up 100%.  So you can't have on spell at 40% and another at 70%.  If you have a spell at 3, it will cast that spell 100% of the time.  Also, this is until the creature runs out of mana.  One the mana runs out, then the creature will start physical attacks until hit has mana to cast another spell.


