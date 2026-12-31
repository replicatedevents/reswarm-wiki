---
title: "Ted"
tags: ["NPC", "Bears", "Quest Giver", "Starter Zone"]
---

# Ted

![Ted](img/bears/idle/Ted.png){ align=right width=150 }

This piece of content contains information obtained through datamining.

Due to the nature of the information, details may be inaccurate or outdated.

<table class="infobox" style="font-size:12px; color:white; width:300px; background:#a58b59;padding:0; border:none; color:#FFF;">
<tbody><tr>
<td colspan="2" style="background-color:#684a12; font-size:2vh; text-align: center; padding: 15px 0; color:#FFF"><b>Ted</b>
</td></tr>
<tr>
<td colspan="2"><center> <span typeof="mw:Error mw:File"></span></center>
</td></tr>
<tr>
<td colspan="2" style="background-color:#684a12; text-align:center">Overview
</td></tr>
<tr>
<td style="padding-left:5px;">Species
</td>
<td>Quest Bear
</td></tr>
<tr>
<td style="padding-left:5px;">Location
</td>
<td>Near the Clover Field and the Wealth Clock.
</td></tr>
<tr>
<td style="padding-left:5px;">Bee Prerequisites
</td>
<td>None
</td></tr>
<tr>
<td colspan="2" style="background-color:#684a12; text-align:center">Color Scheme
</td></tr>
<tr>
<td colspan="2">
<table>
<tbody><tr>
<td><div style="background:#634929; padding:50px 70px; color:#000; border-radius:10px 10px 0 0"> </div>
<div style="background:#FFF; padding:5px 0 20px 10px; color:#000; margin:0 auto; border-radius:0 0 10px 10px">
<p style="margin:0 auto; font-weight:700; font-size:150%; font-family:Source Sans Pro">Fur</p>
<p style="margin:0 auto;font-size: 90%; height: 15px; line-height: 150%;">#634929</p>
</div>
</td><td><div style="background: #554026; padding:50px 70px; color:#000; border-radius:10px 10px 0 0"> </div>
<div style="background:#FFF; padding:5px 0 20px 10px; color:#000; margin:0 auto; border-radius:0 0 10px 10px">
<p style="margin:0 auto; font-weight:700; font-size:150%; font-family:Source Sans Pro">Fur Shade</p>
<p style="margin:0 auto;font-size: 90%;height: 15px; line-height: 150%;">#554026</p>
</div>
</td></tr>
<tr>
<td><div style="background:linear-gradient(to bottom, #634929 15%, #C8A77F 85%); padding:50px 70px; color:#000; border-radius:10px 10px 0 0"> </div>
<div style="background:#FFF; padding:5px 0 5px 10px; color:#000; margin:0 auto; border-radius:0 0 10px 10px">
<p style="margin:0 auto; font-weight:700; font-size:150%; font-family:Source Sans Pro">Snout</p>
<p style="margin:0 auto;font-size: 90%;height: 15px; line-height: 150%;">#634929</p>
<p style="margin:0 auto;font-size: 90%;height: 15px; line-height: 100%;">#C8A77F</p>
</div>
</td><td><div style="background:#785d3d; padding:50px 70px; color:#000; border-radius:10px 10px 0 0"> </div>
<div style="background:#FFF; padding:5px 0 20px 10px; color:#000; margin:0 auto; border-radius:0 0 10px 10px">
<p style="margin:0 auto; font-weight:700; font-size:150%; font-family:Source Sans Pro">Torso</p>
<p style="margin:0 auto;font-size: 90%; height: 15px; line-height: 150%;">#785d3d</p>
</div>
</td></tr>
<tr>
<td><div style="background:#94744e; padding:50px 70px; color:#000; border-radius:10px 10px 0 0"> </div>
<div style="background:#FFF; padding:5px 0 20px 10px; color:#000; margin:0 auto; border-radius:0 0 10px 10px">
<p style="margin:0 auto; font-weight:700; font-size:150%; font-family:Source Sans Pro">Arms</p>
<p style="margin:0 auto;font-size: 90%;height: 15px; line-height: 150%;">#94744e</p>
</div>
</td><td><div style="background:#634b2f; padding:50px 70px; color:#000; border-radius:10px 10px 0 0"> </div>
<div style="background:#FFF; padding:5px 0 20px 10px; color:#000; margin:0 auto; border-radius:0 0 10px 10px">
<p style="margin:0 auto; font-weight:700; font-size:150%; font-family:Source Sans Pro">Legs</p>
<p style="margin:0 auto;font-size: 90%;height: 15px; line-height: 150%;">#634b2f</p>
</div>
</td></tr>

</tbody></table>
</td></tr></tbody></table>

**Ted** is a [quest giver](quest-givers.md) and one of eight permanent bears that can be accessed in the game, the others being [Honey Bear](honey-bear.md), [Miss Buttercup](miss-buttercup.md), [Bambo](bambo.md), [Professor Buck](professor-buck.md), [Madame Velvet](madame-velvet.md), [Chef Penny](chef-penny.md), and [Mrs. Petalita](mrs-petalita.md). He is located behind the [Clover Field](clover-field.md) and next to the [Wealth Clock](wealth-clock.md) and the Top Ted Helpers leaderboard. His [quests](quests.md) primarily focus on collecting [pollen](pollen.md) from randomized [fields](fields.md). After initiating a quest, a new one will be available in 1 hour.

## Quests

Ted is an infinite quest giver. His quests requires collecting pollen from a selection of fields, scaling up in difficulty the more the player completes, with the reward also getting bigger the more difficult it gets. Certain quests are only given if the player has reached a minimum number of bees.

### Scaling

The amount of quests the player has to collect from a field is defined by the function \(P(x)\), where \(x\) is a hard-coded number that is different for each quest. The value of \(P(x)\) scales with the number of Ted quests the player has done.

The function \(P(x)\) is defined as follows:

* \(cnt\) be the number of Ted quests the player has done as of claiming the quest.
* We define 3 variables:
  * \(base=\left\lfloor {\frac {2500\times x+0.5}{100}}\right\rfloor \times 100\)
  * \(inc=\left\lfloor {\frac {5000\times x+0.5}{100}}\right\rfloor \times 100\)
  * \(max=\left\lfloor {\frac {10000000000000\times x+0.5}{100}}\right\rfloor \times 100\)
* Then, we take the following steps:
  * \(basePollen=base+cnt\times inc\)
  * \(scaling\) be equal to:
    * \({({\frac {cnt}{1000}})}^{4}\) if \({\frac {cnt}{1000}}<1\)
    * \({({\frac {cnt}{1000}})}^{2}\) otherwise
  * \(requiredPollen=basePollen+(max-basePollen)\times scaling\)
  * \(interval=10^{\max(\left\lfloor \log _{10}(requiredPollen)\right\rfloor -1,1)}\)
  * \(roundedPollen=\left\lfloor {\frac {requiredPollen}{interval}}+0.5\right\rfloor \times interval\)
  * The function returns \(roundedPollen\).

### Possible quests

There are a total of 41 different quests Ted can give.

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Quest name
</th>
<th>Minimum number of<br/>bees required
</th>
<th>Requirements
</th></tr>
<tr>
<td>Ted: Sun-Dand
</td>
<td>0
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Sunflower Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Dandelion Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Mush-Clove
</td>
<td>0
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Clover Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Bluf-Clove
</td>
<td>0
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Clover Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Blue Flower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Mush
</td>
<td>0
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Bluf
</td>
<td>0
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Blue Flower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Clove
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1)\)</span> Pollen from Clover Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Straw-Spide
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Strawberry Field.</li>
<li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Spider Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Bamb-Spide
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Bamboo Field.</li>
<li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Spider Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Bamb-Mush
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Bamboo Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Straw-Sun
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Strawberry Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Sunflower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Clov-Spide
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> Blue Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Clover Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Spider Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Spide
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.1)\)</span> Pollen from Spider Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Straw
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.1)\)</span> Pollen from Strawberry Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Bamb
</td>
<td>5
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.1)\)</span> Pollen from Bamboo Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Pinap-Clov
</td>
<td>10
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Blue Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pineapple Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Clover Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Pinap-Dand
</td>
<td>10
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pineapple Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Dandelion Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Pinap-Bamb
</td>
<td>10
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pineapple Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Bamboo Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Pinap-Straw
</td>
<td>10
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pineapple Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Strawberry Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Cact
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.1)\)</span> Pollen from Cactus Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Cact-Sun
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Cactus Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Sunflower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Pump-Bluf
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Blue Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pumpkin Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Blue Flower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Cact-Rose
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Cactus Field.</li>
<li>Collect <span class="arithmatex">\(P(0.5)\)</span> Pollen from Rose Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Pine-Mush
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Blue Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pine Tree Forest.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Pine-Straw
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pine Tree Forest.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Strawberry Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Rose-Bamb
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Rose Field.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Bamboo Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Pump-Dand
</td>
<td>15
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.6)\)</span> Pollen from Pumpkin Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Dandelion Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Mount-Mush
</td>
<td>25
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Mountain Top Field.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Mount-Bluf
</td>
<td>25
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Blue Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Mountain Top Field.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Blue Flower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Mount
</td>
<td>25
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.2)\)</span> Pollen from Mountain Top Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Mount-Spide-Rose-Pinap
</td>
<td>25
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Mountain Top Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Spider Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Rose Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Pineapple Patch.</li></ul>
</td></tr>
<tr>
<td>Ted: Mount-Bamb-Pump-Sun
</td>
<td>25
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Mountain Top Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Bamboo Field.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Pumpkin Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.2)\)</span> Pollen from Sunflower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Coco-Bluf
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Blue Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Coconut Field.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Blue Flower Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Coco-Mush
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Coconut Field.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Pepp-Pinap
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Pepper Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Pineapple Patch.</li></ul>
</td></tr>
<tr>
<td>Ted: White-Pepp-Bamb
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> White Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Pepper Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.4)\)</span> Pollen from Bamboo Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Coco-Pepp-Clove-Pine
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Coconut Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Pepper Patch.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Clover Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Pine Tree Forest.</li></ul>
</td></tr>
<tr>
<td>Ted: Coco-Mount-Cact-Rose
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Coconut Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Mountain Top Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Cactus Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Rose Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Coco
</td>
<td>35
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.2)\)</span> Pollen from Coconut Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Solo-Stump
</td>
<td>40
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(1.2)\)</span> Pollen from Stump Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Red-Stump-Mush
</td>
<td>40
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Stump Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Mushroom Field.</li></ul>
</td></tr>
<tr>
<td>Ted: Blue-Stump-Rose
</td>
<td>40
</td>
<td>
<ul><li>Collect <span class="arithmatex">\(P(0.8)\)</span> Red Pollen.</li>
<li>Collect <span class="arithmatex">\(P(0.7)\)</span> Pollen from Stump Field.</li>
<li>Collect <span class="arithmatex">\(P(0.3)\)</span> Pollen from Rose Field.</li></ul>
</td></tr></tbody></table>

## Rewards

Each quest always rewards 1 [Ticket](ticket.md), and increasing amounts of [Royal Serums](royal-serum.md) and [Honey](honey.md) depending on the difficulty of the current quest. Every 3 quests, the player is also rewarded 3 [Candy Beans](candy-beans.md). Certain thresholds may reward other items as well.

The amount of [Royal Serums](royal-serum.md) rewarded can be found using the below table.

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Number of quests completed
</th>
<th><img alt="Royal Serum" height="35" src="img/Royal_Jelly.png" width="35"/><a href="royal-serum.html"><span class="color-template color-template-royal-jelly color-template-background-clip">Royal Serum</span></a> amount
</th></tr>
<tr>
<td>0-5</td>
<td>1
</td></tr>
<tr>
<td>6-15</td>
<td>2
</td></tr>
<tr>
<td>16-25</td>
<td>3
</td></tr>
<tr>
<td>26-30</td>
<td>5
</td></tr>
<tr>
<td>31-40</td>
<td>10
</td></tr>
<tr>
<td>41-50</td>
<td>20
</td></tr>
<tr>
<td>51-60</td>
<td>30
</td></tr>
<tr>
<td>61-75</td>
<td>50
</td></tr>
<tr>
<td>76-100</td>
<td>100
</td></tr>
<tr>
<td>101-110</td>
<td>125
</td></tr>
<tr>
<td>111-120</td>
<td>150
</td></tr>
<tr>
<td>121-125</td>
<td>250
</td></tr>
<tr>
<td>126-150</td>
<td>500
</td></tr>
<tr>
<td>151-200</td>
<td>750
</td></tr>
<tr>
<td>201-225</td>
<td>1,000
</td></tr>
<tr>
<td>226-250</td>
<td>1,500
</td></tr>
<tr>
<td>251-300</td>
<td>2,000
</td></tr>
<tr>
<td>301-350</td>
<td>3,000
</td></tr>
<tr>
<td>351-400</td>
<td>5,000
</td></tr>
<tr>
<td>401-450</td>
<td>7,500
</td></tr>
<tr>
<td>451-500</td>
<td>10,000
</td></tr>
<tr>
<td>501-525</td>
<td>12,500
</td></tr>
<tr>
<td>526-550</td>
<td>15,000
</td></tr>
<tr>
<td>551-575</td>
<td>25,000
</td></tr>
<tr>
<td>576-600</td>
<td>50,000
</td></tr>
<tr>
<td>601-700</td>
<td>100,000
</td></tr>
<tr>
<td>701-800</td>
<td>250,000
</td></tr>
<tr>
<td>801-900</td>
<td>500,000
</td></tr>
<tr>
<td>901-1,000</td>
<td>1,000,000
</td></tr>
<tr>
<td>1,001-1,250</td>
<td>1,250,000
</td></tr>
<tr>
<td>1,251-1,500</td>
<td>1,500,000
</td></tr>
<tr>
<td>1,501-2,000</td>
<td>2,000,000
</td></tr>
<tr>
<td>2,001-2,250</td>
<td>2,250,000
</td></tr>
<tr>
<td>2,251-2,500</td>
<td>2,500,000
</td></tr></tbody></table>

Every known milestone is listed below. Bolded quest numbers are special milestones that Ted notifies the player about in their dialogue.

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Quest Number
</th>
<th>Reward
</th></tr>
<tr>
<td>5
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>3 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>10
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>15
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>20
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>25 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td><b>25</b>
</td>
<td><img alt="Silver Egg" height="25" src="img/Silver_Egg.png" width="25"/>1 <a href="egg.html#silver-egg"><span class="color-template color-template-silver-egg color-template-background-clip">Silver Egg</span></a>
</td></tr>
<tr>
<td>30
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>35
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>1 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oil</span></a>
</td></tr>
<tr>
<td>40
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>45
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>1 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td><b>50</b>
</td>
<td><img alt="Gold Egg" height="25" src="img/Gold_Egg.png" width="25"/>1 <a href="egg.html#gold-egg"><span class="color-template color-template-gold-egg color-template-background-clip">Gold Egg</span></a>
</td></tr>
<tr>
<td>55
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a>
</td></tr>
<tr>
<td>60
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>65
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>70
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td><b>75</b>
</td>
<td><img alt="Crystal Egg" height="25" src="img/Diamond_Egg.png" width="25"/>1 <a href="egg.html#crystal-egg"><span class="color-template color-template-diamond-egg color-template-background-clip">Crystal Egg</span></a>
</td></tr>
<tr>
<td>80
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>10 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>85
</td>
<td><img alt="Piña Colada" height="25" src="img/Tropical_Drink.png" width="25"/>1 <a href="pina-colada.html"><span class="color-template color-template-tropical-drink color-template-background-clip">Piña Colada</span></a>
</td></tr>
<tr>
<td>90
</td>
<td><img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>1 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serum</span></a>
</td></tr>
<tr>
<td>95
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>100 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td><b>100</b>
</td>
<td><img alt="Mythic Egg" height="25" src="img/Mythic_Egg.png" width="25"/>1 <a href="egg.html#mythic-egg"><span class="color-template color-template-mythic-egg color-template-background-clip">Mythic Egg</span></a>
</td></tr>
<tr>
<td>105
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>1 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oil</span></a>
</td></tr>
<tr>
<td>111
</td>
<td><img alt="Box-O-Frogs" height="25" src="img/Box-O-Frogs.png" width="25"/>5 <a href="box-o-frogs.html"><span class="color-template color-template-box-o-frogs color-template-background-clip">Boxes-O-Frogs</span></a>
</td></tr>
<tr>
<td>115
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>1 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>120
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a>
</td></tr>
<tr>
<td>123
</td>
<td><span typeof="mw:Error mw:File"></span>1 <b>Shy Brown Bear Sticker</b>
</td></tr>
<tr>
<td>125
</td>
<td><img alt="Mutation Sweet" height="25" src="img/Atomic_Treat.png" width="25"/>1 <a href="mutation-sweet.html"><span class="color-template color-template-atomic-treat color-template-background-clip">Mutation Sweet</span></a>
</td></tr>
<tr>
<td>130
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>1 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>135
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>140
</td>
<td><img alt="Taffy" height="25" src="img/Glue.png" width="25"/>1 <a href="taffy.html"><span class="color-template color-template-glue color-template-background-clip">Taffy</span></a>
</td></tr>
<tr>
<td>145
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td><b>150</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>100 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td>155
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>160
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>3 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>165
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>1 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>170
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>175
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>100 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td>180
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>185
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>1 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oil</span></a>
</td></tr>
<tr>
<td>190
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a>
</td></tr>
<tr>
<td>195
</td>
<td><img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>1 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serum</span></a>
</td></tr>
<tr>
<td><b>200</b>
</td>
<td><img alt="Mythic Egg" height="25" src="img/Mythic_Egg.png" width="25"/>1 <a href="egg.html#mythic-egg"><span class="color-template color-template-mythic-egg color-template-background-clip">Mythic Egg</span></a>
</td></tr>
<tr>
<td>205
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>210
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>215
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>220
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a>
</td></tr>
<tr>
<td>225
</td>
<td><img alt="Mutation Sweet" height="25" src="img/Atomic_Treat.png" width="25"/>1 <a href="mutation-sweet.html"><span class="color-template color-template-atomic-treat color-template-background-clip">Mutation Sweet</span></a>
</td></tr>
<tr>
<td>230
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>3 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>235
</td>
<td><img alt="Taffy" height="25" src="img/Glue.png" width="25"/>1 <a href="taffy.html"><span class="color-template color-template-glue color-template-background-clip">Taffy</span></a>
</td></tr>
<tr>
<td>240
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>100 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td>245
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td><b>250</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>250 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td>255
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>3 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>260
</td>
<td><img alt="Box-O-Frogs" height="25" src="img/Box-O-Frogs.png" width="25"/>5 <a href="box-o-frogs.html"><span class="color-template color-template-box-o-frogs color-template-background-clip">Boxes-O-Frogs</span></a>
</td></tr>
<tr>
<td>265
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>270
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td><b>275</b>
</td>
<td><img alt="Blessed Gold Egg" height="25" src="img/Gifted_Gold_Egg.png" width="25"/>1 <a href="egg.html#blessed-gold-egg"><span class="color-template color-template-gifted-gold-egg color-template-background-clip">Blessed Gold Egg</span></a>
</td></tr>
<tr>
<td>280
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a>
</td></tr>
<tr>
<td>285
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>3 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>290
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>100 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td>295
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>50 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td><b>300</b>
</td>
<td><img alt="Brown Cub" height="25" src="img/Brown_Cub.png" width="25"/>1 <a href="cub-buddy.html#skins"><span class="color-template color-template-brown-cub color-template-background-clip">Brown Cub</span></a>
</td></tr>
<tr>
<td>305
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>3 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>310
</td>
<td><img alt="Taffy" height="25" src="img/Glue.png" width="25"/>3 <a href="taffy.html"><span class="color-template color-template-glue color-template-background-clip">Taffies</span></a>
</td></tr>
<tr>
<td>315
</td>
<td><img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>3 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serums</span></a>
</td></tr>
<tr>
<td>320
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>325
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>10 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>330
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>75 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>333
</td>
<td><img alt="Box-O-Frogs" height="25" src="img/Box-O-Frogs.png" width="25"/>3 <a href="box-o-frogs.html"><span class="color-template color-template-box-o-frogs color-template-background-clip">Boxes-O-Frogs</span></a>
</td></tr>
<tr>
<td>335
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>150 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td>340
</td>
<td><img alt="Gold Egg" height="25" src="img/Gold_Egg.png" width="25"/>1 <a href="egg.html#gold-egg"><span class="color-template color-template-gold-egg color-template-background-clip">Gold Egg</span></a>
</td></tr>
<tr>
<td>345
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>3 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Beans</span></a>
</td></tr>
<tr>
<td><b>350</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>250 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td>355
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>5 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>360
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>5 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>365
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>370
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>75 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>375
</td>
<td><img alt="Mutation Sweet" height="25" src="img/Atomic_Treat.png" width="25"/>1 <a href="mutation-sweet.html"><span class="color-template color-template-atomic-treat color-template-background-clip">Mutation Sweet</span></a>
</td></tr>
<tr>
<td>380
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>5 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>385
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>10 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>390
</td>
<td><img alt="Gold Egg" height="25" src="img/Gold_Egg.png" width="25"/>1 <a href="egg.html#gold-egg"><span class="color-template color-template-gold-egg color-template-background-clip">Gold Egg</span></a>
</td></tr>
<tr>
<td>395
</td>
<td><img alt="Taffy" height="25" src="img/Glue.png" width="25"/>5 <a href="taffy.html"><span class="color-template color-template-glue color-template-background-clip">Taffies</span></a>
</td></tr>
<tr>
<td><b>400</b>
</td>
<td><img alt="Mythic Egg" height="25" src="img/Mythic_Egg.png" width="25"/>1 <a href="egg.html#mythic-egg"><span class="color-template color-template-mythic-egg color-template-background-clip">Mythic Egg</span></a>
</td></tr>
<tr>
<td>405
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>50 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td>410
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>10 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>415
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>5 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>420
</td>
<td><img alt="Glowberry" height="25" src="img/Neonberry.png" width="25"/>4 <a href="glowberry.html"><span class="color-template color-template-neonberry color-template-background-clip">Glowberries</span></a>
</td></tr>
<tr>
<td><b>425</b>
</td>
<td><img alt="Blessed Crystal Egg" height="25" src="img/Gifted_Diamond_Egg.png" width="25"/>1 <a href="egg.html#blessed-crystal-egg"><span class="color-template color-template-gifted-diamond-egg color-template-background-clip">Blessed Crystal Egg</span></a>
</td></tr>
<tr>
<td>430
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>10 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>435
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>10 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>440
</td>
<td><img alt="Blessed Silver Egg" height="25" src="img/Gifted_Silver_Egg.png" width="25"/>1 <a href="egg.html#blessed-silver-egg"><span class="color-template color-template-gifted-silver-egg color-template-background-clip">Blessed Silver Egg</span></a>
</td></tr>
<tr>
<td>444
</td>
<td><img alt="Box-O-Frogs" height="25" src="img/Box-O-Frogs.png" width="25"/>4 <a href="box-o-frogs.html"><span class="color-template color-template-box-o-frogs color-template-background-clip">Boxes-O-Frogs</span></a>
</td></tr>
<tr>
<td>445
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>3 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Beans</span></a>
</td></tr>
<tr>
<td><b>450</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>250 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td>455
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>5 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Beans</span></a>
</td></tr>
<tr>
<td>460
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>7 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>465
</td>
<td><img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>5 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serums</span></a>
</td></tr>
<tr>
<td>470
</td>
<td><img alt="Taffy" height="25" src="img/Glue.png" width="25"/>5 <a href="taffy.html"><span class="color-template color-template-glue color-template-background-clip">Taffies</span></a>
</td></tr>
<tr>
<td>475
</td>
<td><img alt="Box-O-Frogs" height="25" src="img/Box-O-Frogs.png" width="25"/>5 <a href="box-o-frogs.html"><span class="color-template color-template-box-o-frogs color-template-background-clip">Boxes-O-Frogs</span></a>
</td></tr>
<tr>
<td>480
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>15 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>485
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>75 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>490
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>15 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td>495
</td>
<td><img alt="Gold Egg" height="25" src="img/Gold_Egg.png" width="25"/>1 <a href="egg.html#gold-egg"><span class="color-template color-template-gold-egg color-template-background-clip">Gold Egg</span></a>
</td></tr>
<tr>
<td><b>500</b>
</td>
<td><img alt="Blessing Sweet" height="25" src="img/Star_Treat.png" width="25"/>1 <a href="blessing-sweet.html"><span class="color-template color-template-star-treat color-template-background-clip">Blessing Sweet</span></a>
</td></tr>
<tr>
<td>505
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>15 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>510
</td>
<td><img alt="Taffy" height="25" src="img/Glue.png" width="25"/>5 <a href="taffy.html"><span class="color-template color-template-glue color-template-background-clip">Taffies</span></a>
</td></tr>
<tr>
<td>515
</td>
<td><img alt="Field Dice" height="25" src="img/Field_Dice.png" width="25"/>8 <a href="field-dice.html"><span class="color-template color-template-field-dice color-template-background-clip">Field Dice</span></a>
</td></tr>
<tr>
<td>520
</td>
<td><img alt="Piña Colada" height="25" src="img/Tropical_Drink.png" width="25"/>10 <a href="pina-colada.html"><span class="color-template color-template-tropical-drink color-template-background-clip">Piña Coladas</span></a>
</td></tr>
<tr>
<td>525
</td>
<td><img alt="Crystal Egg" height="25" src="img/Diamond_Egg.png" width="25"/>1 <a href="egg.html#crystal-egg"><span class="color-template color-template-diamond-egg color-template-background-clip">Crystal Egg</span></a>
</td></tr>
<tr>
<td>530
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>25 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>535
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>5 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Beans</span></a>
</td></tr>
<tr>
<td>540
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>75 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>545
</td>
<td><img alt="Pocket Converter" height="25" src="img/Micro-Converter.png" width="25"/>15 <a href="pocket-converter.html"><span class="color-template color-template-micro-converter color-template-background-clip">Pocket Converters</span></a>
</td></tr>
<tr>
<td><b>550</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>250 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td>555
</td>
<td><img alt="Box-O-Frogs" height="25" src="img/Box-O-Frogs.png" width="25"/>5 <a href="box-o-frogs.html"><span class="color-template color-template-box-o-frogs color-template-background-clip">Boxes-O-Frogs</span></a>
</td></tr>
<tr>
<td>560
</td>
<td><img alt="Fruit Drops" height="25" src="img/Gumdrops.png" width="25"/>200 <a href="fruit-drops.html"><span class="color-template color-template-gumdrops color-template-background-clip">Fruit Drops</span></a>
</td></tr>
<tr>
<td>565
</td>
<td><img alt="Catalyst" height="25" src="img/Enzymes.png" width="25"/>25 <a href="catalyst.html"><span class="color-template color-template-enzymes color-template-background-clip">Catalyst</span></a>
</td></tr>
<tr>
<td>570
</td>
<td><img alt="Sunflower Oil" height="25" src="img/Oil.png" width="25"/>25 <a href="sunflower-oil.html"><span class="color-template color-template-oil color-template-background-clip">Sunflower Oils</span></a>
</td></tr>
<tr>
<td>575
</td>
<td><img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>7 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Beans</span></a>
</td></tr>
<tr>
<td>580
</td>
<td><img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>10 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serums</span></a>
</td></tr>
<tr>
<td>585
</td>
<td><img alt="Piña Colada" height="25" src="img/Tropical_Drink.png" width="25"/>15 <a href="pina-colada.html"><span class="color-template color-template-tropical-drink color-template-background-clip">Piña Coladas</span></a>
</td></tr>
<tr>
<td>590
</td>
<td><img alt="Sourberry" height="25" src="img/Bitterberry.png" width="25"/>100 <a href="sourberry.html"><span class="color-template color-template-bitterberry color-template-background-clip">Sourberries</span></a>
</td></tr>
<tr>
<td>595
</td>
<td><img alt="Mutation Sweet" height="25" src="img/Atomic_Treat.png" width="25"/>3 <a href="mutation-sweet.html"><span class="color-template color-template-atomic-treat color-template-background-clip">Mutation Sweets</span></a>
</td></tr>
<tr>
<td><b>600</b>
</td>
<td><img alt="Mythic Egg" height="25" src="img/Mythic_Egg.png" width="25"/>1 <a href="egg.html#mythic-egg"><span class="color-template color-template-mythic-egg color-template-background-clip">Mythic Egg</span></a>
</td></tr>
<tr>
<td><b>650</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>250 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td><b>700</b>
</td>
<td><img alt="Mythic Egg" height="25" src="img/Mythic_Egg.png" width="25"/>1 <a href="egg.html#mythic-egg"><span class="color-template color-template-mythic-egg color-template-background-clip">Mythic Egg</span></a>
</td></tr>
<tr>
<td><b>750</b>
</td>
<td><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>500 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a>
</td></tr>
<tr>
<td><b>800</b>
</td>
<td><img alt="Mythic Egg" height="25" src="img/Mythic_Egg.png" width="25"/>1 <a href="egg.html#mythic-egg"><span class="color-template color-template-mythic-egg color-template-background-clip">Mythic Egg</span></a>
</td></tr>
<tr>
<td><b>1000</b>
</td>
<td><img alt="Blessing Sweet" height="25" src="img/Star_Treat.png" width="25"/>5 <a href="blessing-sweet.html"><span class="color-template color-template-star-treat color-template-background-clip">Blessing Sweets</span></a>
</td></tr></tbody></table>

## Dialogue

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Quest
</th>
<th>Dialogue
</th></tr>
<tr>
<td>First quest
</td>
<td>Hey there bud! Ready to get started? The road to an awesome hive is paved by [Royal Serum]! If you want to unlock Epic, Legendary, and even Mythic Bees, you'll need [Royal Serum] for sure. I've got plenty to share, and not just [Royal Serum]... After certain milestones, I'll give all sorts of cool rewards, including Gold, Diamond, and even Mythic [Eggs]! But those'll <i>[sic] </i>come way down the road. For now, let's keep it simple. Check out the quest I've put in your Quest Menu, and report back when you've collected all the pollen.
<p><i>-During-</i>
</p><p>Looks like you haven't quite finished my quest yet. Check the quest menu, then collect all of the requested pollen. Come back when the meters are filled all the way up, and I'll give you your prize!
</p><p><i>-Completion-</i>
</p><p>Great job bud! Here's some [Royal Serum]. You've completed [# of Ted quests] of my quests so far. Complete [#] more, and I'll give you [milestone reward]. And if you complete [#] more, I'll give you a [major milestone reward]! I haven't quite finished preparing the next quest for you. Come back to me in [time left], and we'll be ready to roll.
</p>
</td></tr>
<tr>
<td>Repeatable Quests
</td>
<td>Welcome back! You ready for a new quest? Complete it and I'll give you some [Royal Serum] - and a [Ticket]! You've completed [# of Ted quests] of my quests so far. And every new quest becomes a bit more challenging. Check your Quest Menu to see what's up next!
<p><i>-During-</i>
</p><p>Looks like you haven't quite finished my quest yet. Check the quest menu, then collect all of the requested pollen. Come back when the meters are filled all the way up, and I'll give you your prize!
</p><p><i>-Completion-</i>
</p><p>Great job bud! Here's some [Royal Serum]. You've completed [# of Ted quests] of my quests so far. Complete [#] more, and I'll give you [milestone reward]. And if you complete [#] more, I'll give you a [major milestone reward]!<br/>
</p><p><i>Past Cooldown</i><br/>
Looks like it's been over an hour since I gave you your last quest. Talk to me again when you're ready for the next one.
</p><p><i>Cooldown</i>
</p><p>I haven't quite finished preparing the next quest for you. Come back to me in [time left], and we'll be ready to roll.
</p>
</td></tr>
<tr>
<td>Reaching Major Milestone
</td>
<td><i>Completion</i>
<p>Great job bud! Here's some [Royal Serum]. And, more importantly, a [milestone reward]! You've completed [# of Ted quests] of my quests so far. Complete [#] more, and I'll give you [milestone reward]. And if you complete [#] more, I'll give you a [major milestone reward]!
</p>
</td></tr>
<tr>
<td>Reaching Minor Milestone
</td>
<td><i>Completion</i>
<p>Great job bud! Here's some [Royal Serum]. And, as a bonus: [milestone reward]! You've completed [# of Ted quests] of my quests so far. Complete [#] more, and I'll give you [milestone reward]. And if you complete [#] more, I'll give you a [major milestone reward]!
</p>
</td></tr>
<tr>
<td>Cooldown
</td>
<td>Remember, I can only give one quest once an hour. I need a bit more time to finish preparing your next reward. Check back with me in [time left], and we'll be ready to go!
</td></tr>
<tr>
<td>Exclusive Beesmas Dialogue 2018
</td>
<td>What's up, bud? <b>You are given a choice to give a present to Ted or continue talking like normal. You choose to give him a present.</b> Ah, of course! Time to exchange some Beemas gifts. Let me see what you got me this year... Whoa! A 1-year subscription to Bearmazon Prime! I'll get so much out of this, you have NO idea! Thanks buddy. Here's a little something I know you're gonna love as well.
</td></tr>
<tr>
<td>Exclusive Beesmas Dialogue 2020
</td>
<td>Man, it's cold! <b>You are given a choice to give a present to Ted or continue talking like normal. You choose to give him a present.</b> But not too cold for us to exchange gifts! SO what is it, huh? What'd you get ol' Ted? Whoa! A 1-year subscription to Bearmazon Prime! I'll get so much out of this, you have NO idea! Thanks bud. Now look at what I got you, including the [Royal Serum Ornament]! With this on the Beesmas Tree, you'll receive the following boosts: +25% Convert Rate; +25% Capacity in the Clover Field; and +20% Pollen from "Blast" abilities! Happy Beesmas!
</td></tr>
<tr>
<td>Exclusive Beesmas Dialogue 2021
</td>
<td>Man, it's cold! <b>You are given a choice to give a present to Ted or continue talking like normal. You choose to give him a present.</b> But not too cold for us to exchange gifts! So what is it, huh? What'd you get ol' Ted? Whoa! A 1 year subscription to Bearmazon Prime! I'll get so much out of this, you have NO idea! Thanks bud. Now look at what I got you, including the [Royal Serum Ornament]! With that on the Beesmas Tree, you'll receive the following boosts: +25% Convert Rate; +25% Capacity in the Clover Field; And +20% Pollen from "Blast" abilities! Happy Beesmas!
</td></tr>
<tr>
<td>Exclusive Beesmas Dialogue 2022
</td>
<td>Man, it's cold! <b>You are given a choice to give a present to Ted or continue talking like normal. You choose to give him a present.</b> Maybe your present will help warm me up! Can't wait to find out. ...(krumple krumple)... Whoa! A 25$ Ubear Eats gift card! I'm ordering some warm soup and hot cocoa right away. I hope they deliver to ROBLOX games... Thanks bud. Now check out what I got you, some [Royal Serum], a [Taffy]... And the [Royal Serum Ornament]! With that on the Beesmas Tree, you'll receive the following boosts: +25% Convert Rate +25% Capacity in the Clover Field And +20% Pollen from "Blast" abilities! Happy Beesmas!
</td></tr>
<tr>
<td>Exclusive Beesmas Dialogue 2024 Summer
</td>
<td>Man, it's REALLY cold this summer! <b>You are given a choice to give a present to Ted or continue talking like normal. You choose to give him a present.</b> You got something in that [Gift Box] that could warm me up? ...(krumple krumple)... Whoa! It's a 90 day membership to Beequinox, the bougiest bee-themed gym around! I think they've even got a steam room! That'll warm me up for sure. Is this you hinting that I need to work out more? Haha! Just playing. Thanks bud! Now check out what I got YOU: the [Royal Serum Ornament]! With that on the Beesmas Tree, you'll receive the following boosts: +25% Convert Rate, +25% Capacity in the Clover Field And +20% Pollen from "Blast" abilities! Happy Beesmas!
</td></tr>
<tr>
<td>Exclusive Beesmas Dialogue 2024 Winter
</td>
<td>Brrrr, it's cold! <b>You are given a choice to give a present to Ted or continue talking like normal. You choose to give him a present.</b> But not too cold for us to exchange gifts! So what is it, huh? What'd you get ol' Ted? ...(krumple krumple)... Whoa! A 12 month subscription to ChatGPBee! Not sure exactly how I'll use this, but I'll try it out! Maybe it can come up with quests to give you. Or maybe it can just keep me company. Thanks bud! Now look at what I got you, including the [Royal Serum Ornament]! With that on the Beesmas Tree, you'll receive the following boosts: +25% Convert Rate +25% Capacity in the Clover Field And +20% Pollen from "Blast" abilities! Happy Beesmas!
</td></tr></tbody></table>

## Beesmas Quest - Ted's Stockings

### 2025

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Requirements
</th>
<th>Rewards
</th></tr>
<tr>
<td>
<ul><li>Collect 2,500,000 <a href="pollen.html">Pollen</a> from the <a href="clover-field.html">Clover Field</a>.</li>
<li>Pop 10 Blooms in the Clover Field.</li>
<li>Collect 5 <a href="field-dice.html">Field Dice</a></li>
<li>Defeat 25 <a href="ladybug.html">Ladybugs</a></li>
<li>Defeat 25 <a href="rhino-beetle.html">Rhino Beetles</a></li></ul>
</td>
<td><img alt="Honey" height="25" src="img/Honey.png" width="25"/>5,000,000 <a href="honey.html"><span class="color-template color-template-honey">Honey</span></a><br/>
<p><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>10 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a><br/>
<img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>1 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serum</span></a><br/>
<img alt="Smooth Dice" height="25" src="img/Smooth_Dice.png" width="25"/>5 <a href="smooth-dice.html"><span class="color-template color-template-smooth-dice color-template-background-clip">Smooth Dice</span></a><br/>
<img alt="Snowflake" height="25" src="img/Snowflake.png" width="25"/>25 <a href="snowflake.html"><span class="color-template color-template-snowflake color-template-background-clip">Snowflakes</span></a><br/>
Access to the <a href="stockings.html">Stockings</a>
</p>
</td></tr></tbody></table>

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Quest
</th>
<th>Dialogue
</th></tr>
<tr>
<td>Ted's Stockings
</td>
<td>
<p>Hey there bud! Merry Beesmas! You know, [Gift Boxes] are great and all, but there's something even better. Usually, they'd be hanging right on those hooks! That's right. I'm talking about stockings, stuffed full of goodies! But I've ran out of stuff to stuff them with. Hey... Could you help me gather more stuff? Just as a heads up, it won't be easy... Here's everything we'll need: Collect 2,500,00 Pollen from the Clover Field... Pop 10 Blooms in the Clover Field... Collect 5 [Field Dice]... And defeat 25 Ladybugs and Rhino Beetles!
</p><p><i>- During -</i><br/>
N/A
</p><p><i>- Completion -</i><br/>
That's all we need. Lets [sic] stuff these stockings right up! We're putting a little bit of everything in here... Alright! Those are some well-stuffed Stockings! Double-stuffed with Beesmas fluff! Now that there [sic] up there, you can use the Stockings once every hour. You'll get 3 suprises [sic] each time, and you never know what they'll be! But I can guarantee at least 1 will be a Beequip for your bees to enjoy. Once you obtain a [Beequip Case], that is. Thanks for the help bud! Happy Honeydays!
</p>
</td></tr></tbody></table>

## Other Quests

## Old Repeatable Quests

This was removed from the game.

The quests required you to collect pollen from 1 field in a certain zone, with the pollen requirement changing depending on the number of bees in the player's [hive](hive.md), and the zone the field is in.

These quests had a 4-hour cooldown in between quests, as opposed to the current 1-hour cooldown.

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th rowspan="2">Number of bees (tier)
</th>
<th colspan="3">Pollen requirement
</th>
<th rowspan="2">Rewards
</th></tr>
<tr>
<th><a href="sunflower-field.html">Sunflower Field</a>, <a href="dandelion-field.html">Dandelion Field</a>, <a href="clover-field.html">Clover Field</a>, <a href="mushroom-field.html">Mushroom Field</a>, <a href="blue-flower-field.html">Blue Flower Field</a>
</th>
<th><a href="strawberry-field.html">Strawberry Field</a>, <a href="bamboo-field.html">Bamboo Field</a>, <a href="spider-field.html">Spider Field</a>, <a href="pineapple-patch.html">Pineapple Patch</a>
</th>
<th><a href="pumpkin-patch.html">Pumpkin Patch</a>, <a href="cactus-field.html">Cactus Field</a>, <a href="pine-tree-forest.html">Pine Tree Forest</a>, <a href="rose-field.html">Rose Field</a>
</th></tr>
<tr>
<th>&lt;5 Bees (tier 1)
</th>
<td>5,000</td>
<td>N/A</td>
<td>N/A
</td>
<td><img alt="Royal Serum" height="25" src="img/Royal_Jelly.png" width="25"/>1 <a href="royal-serum.html"><span class="color-template color-template-royal-jelly color-template-background-clip">Royal Serum</span></a><br/>
<p><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>1 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Ticket</span></a><br/>
</p>
</td></tr>
<tr>
<th>5-14 Bees (tier 2)
</th>
<td>8,500</td>
<td>17,000</td>
<td>N/A
</td>
<td><img alt="Royal Serum" height="25" src="img/Royal_Jelly.png" width="25"/>1 <a href="royal-serum.html"><span class="color-template color-template-royal-jelly color-template-background-clip">Royal Serum</span></a><br/>
<p><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>1 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Ticket</span></a><br/>
<img alt="Honey" height="25" src="img/Honey.png" width="25"/>10,000 <a href="honey.html"><span class="color-template color-template-honey">Honey</span></a><br/>
<img alt="Sweet" height="25" src="img/Treat.png" width="25"/>10 <a href="sweet.html"><span class="color-template color-template-treat">Sweets</span></a> (20% chance)
</p>
</td></tr>
<tr>
<th>15-24 Bees (tier 3)
</th>
<td>15,000</td>
<td>30,000</td>
<td>45,000
</td>
<td><img alt="Royal Serum" height="25" src="img/Royal_Jelly.png" width="25"/>1 <a href="royal-serum.html"><span class="color-template color-template-royal-jelly color-template-background-clip">Royal Serum</span></a><br/>
<p><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>1 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Ticket</span></a><br/>
<img alt="Honey" height="25" src="img/Honey.png" width="25"/>20,000 <a href="honey.html"><span class="color-template color-template-honey">Honey</span></a><br/>
<img alt="Sweet" height="25" src="img/Treat.png" width="25"/>25 <a href="sweet.html"><span class="color-template color-template-treat">Sweets</span></a> (20% chance)<br/>
<img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a> (10% chance)
</p>
</td></tr>
<tr>
<th>25-29 Bees (tier 4)
</th>
<td>100,000</td>
<td>200,000</td>
<td>300,000
</td>
<td><img alt="Royal Serum" height="25" src="img/Royal_Jelly.png" width="25"/>1 <a href="royal-serum.html"><span class="color-template color-template-royal-jelly color-template-background-clip">Royal Serum</span></a><br/>
<p><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>2 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a><br/>
<img alt="Honey" height="25" src="img/Honey.png" width="25"/>50,000 <a href="honey.html"><span class="color-template color-template-honey">Honey</span></a><br/>
<img alt="Sweet" height="25" src="img/Treat.png" width="25"/>50 <a href="sweet.html"><span class="color-template color-template-treat">Sweets</span></a> (20% chance)<br/>
<img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a> (20% chance)
</p>
</td></tr>
<tr>
<th>30+ Bees (tier 5)
</th>
<td>250,000</td>
<td>500,000</td>
<td>750,000
</td>
<td><img alt="Royal Serum" height="25" src="img/Royal_Jelly.png" width="25"/>1 <a href="royal-serum.html"><span class="color-template color-template-royal-jelly color-template-background-clip">Royal Serum</span></a><br/>
<p><img alt="Ticket" height="25" src="img/Ticket.png" width="25"/>2 <a href="ticket.html"><span class="color-template color-template-ticket color-template-background-clip">Tickets</span></a><br/>
<img alt="Honey" height="25" src="img/Honey.png" width="25"/>200,000 <a href="honey.html"><span class="color-template color-template-honey">Honey</span></a><br/>
<img alt="Sweet" height="25" src="img/Treat.png" width="25"/>100 <a href="sweet.html"><span class="color-template color-template-treat">Sweets</span></a> (20% chance)<br/>
<img alt="Wonder Bean" height="25" src="img/Magic_Bean.png" width="25"/>1 <a href="wonder-bean.html"><span class="color-template color-template-magic-bean color-template-background-clip">Wonder Bean</span></a> (20% chance)<br/>
<img alt="Blessed Serum" height="25" src="img/Star_Jelly.png" width="25"/>1 <a href="royal-serum.html#blessed-serum"><span class="color-template color-template-star-jelly color-template-background-clip">Blessed Serum</span></a> (2% chance)
</p>
</td></tr></tbody></table>

<table class="article-table mw-collapsible mw-collapsed">
<tbody><tr>
<th>Type
</th>
<th>Dialogue
</th></tr>
<tr>
<td>Initial (First Talk)
</td>
<td>Hey there! I'm Ted. You ever heard of [Royal Serum]? It's a special food that changes a bee's type! Apply it to a bee's honeycomb cell, and it'll instantly transform! The great thing is the new type will always be Rare, Epic, or Legendary. Well, I happen to have a LOT of [Royal Serum]. Don't ask me how I got it. And if you complete my quests I'll give you some. I'll only give you 1 quest every 4 hours, though. Come talk to me again whenever you're ready for a quest!
</td></tr>
<tr>
<td>Quests
</td>
<td>Welcome back! You ready for a new quest? Complete it and I'll give you a jar of [Royal Serum] and a [Ticket]! Check your Quest menu to see your next task.
<p><i>-During-</i>
</p><p>Looks like you haven't quite finished my quest. Check the quest menu, then collect pollen from the field I've written down. Come back when the meter is filled all the way up. 
</p><p><i>-Completion-</i>
</p><p>Great job bud! Here's a [Royal Serum]! Apply it to a bee's honeycomb cell and the bee will transform into a new type. In 4 hours, I'll have another quest ready for you.
</p><p><i>-Cooldown-</i>
</p><p>Remember, I'll only give you 1 quest every 4 hours. I need some time to prepare your next rewards!
</p>
</td></tr></tbody></table>

## Trivia

* Before the 2020-04-19 Update, Ted's quests only focused on a single [Field](fields.md) and were scaled relative to the number of bees in the player's hive.
* Prior to the 2018-09-10 update, Ted gave a "daily" quest every 16 hours. However, after the 2018-09-10 update, it changed to 4 hours. After the 2020-04-19 update, he gave a quest every hour.
* There is a [Royal Serums](royal-serum.md) token on a hill behind Ted. The player can reach it by having high [Jump Power](system-page.md#jump-power) or by using the [Leaf Parachute](leaf-parachute.md) or [Hang Glider](hang-glider.md) and glide down to it from the top of the [Blue HQ](blue-hq.md) roof.
* He is one of the three permanent Bears that can be found in the [Starter Zone](starter-zone.md), the others being [Honey Bear](honey-bear.md) and [Miss Buttercup](miss-buttercup.md).
* Ted, [Chef Penny](chef-penny.md), and Honey Bear are the only three bears with infinite quests.
  * Ted is typically the first bear to start giving endless quests for new players. He is also one of the six quest givers that give repeating quests.
* Ted is the only bear that guarantees royal serum and tickets for the completion of each quest.
* Ted uses the [Knight Animation Package](https://www.roblox.com/bundles/68/Knight-Animation-Package), the same as [Leon](leon.md).
* He, Honey Bear, and Miss Buttercup were "Nice" in 2018, as stated by [Santa Claws](santa-claws.md) during the Beesmas 2018 Event.
* If the player gave Ted a [Gift Box](gift-box.md) during the Beesmas 2018 Event, he would give a blessed serum and [Clover Field](clover-field.md) [Boost](field-boost.md) x4.
* The Brown Cub rewarded for completing 300 of Ted's quests is one of the six [Cub Buddy](cub-buddy.md) skins.
  * Lipsisas was the first player to get a Brown Cub Buddy skin.
* The Beesmas 2020 present dialogue is a merge of Beesmas 2018 and 2019.
* Ted is the only NPC that you can give presents to that could receive the same present twice.
* Ted is the only infinite quest bear whose quests scale in difficulty.
* Excluding event quests, Honey Bear & Ted are the only bears that *only* require pollen to be collected.
* If someone somehow gets the Brown Cub Buddy from Ted without owning a Cub Buddy first, they will need to obtain the Black Cub as it only acts as "equipment" for the Cub Buddy.
* Ted is stated to have known [Mrs. Petalita](mrs-petalita.md) since he was a cub.
  * Ted is also stated by [Mrs. Petalita](mrs-petalita.md) to be very reserved - meaning he does not let on much to others.
* Ted is one of the 3 Bears along with M0U23 and Santa Claws to give out a cub buddy
* Ted visited the Wind Shrine as revealed by [Mrs. Petalita](mrs-petalita.md). It is unknown what he was doing, but he was not donating.
* Ted is stated by [Honey Bear](honey-bear.md) to spend most of his time near the [Clover Field](clover-field.md). Coincidentally, the same field that is above [King Beetle’s Lair](king-beetle-s-lair.md). Honey Bear also states that it could have something to do with his [Royal Serum](royal-serum.md) stockpile.

<table class="mw-collapsible NavTable">
<tbody><tr>
<th class="NavTitle" colspan="3">Quest Givers
</th></tr>
<tr>
<th class="NavCategory">Permanent Bears
</th>
<td class="NavLinks NavLinksBasicOdd"><img alt="Honey Bear" height="35" src="img/Black_Bear.png" width="44"/> <b><a href="honey-bear.html">Honey Bear</a></b> • <img alt="Miss Buttercup" height="35" src="img/bears/Mother_Bear.png" width="44"/> <b><a href="miss-buttercup.html">Miss Buttercup</a></b> • <span typeof="mw:Error mw:File"></span> <b><strong class="mw-selflink selflink">Ted</strong></b> • <img alt="Bambo" height="35" src="img/Panda_Bear.png" width="44"/> <b><a href="bambo.html">Bambo</a></b> • <img alt="Professor Buck" height="35" src="img/bears/Science_Bear.png" width="44"/> <b><a href="professor-buck.html">Professor Buck</a></b>
<p><img alt="Madame Velvet" height="35" src="img/Dapper_Bear.png" width="35"/> <b><a href="madame-velvet.html">Madame Velvet</a></b> • <img alt="Chef Penny" height="35" src="img/bears/Polar_Bear.png" width="44"/> <b><a href="chef-penny.html">Chef Penny</a></b> • <img alt="M0U23" height="35" src="img/bears/Robo_Bear.png" width="44"/> <b><a href="m0u23.html">M0U23</a></b> •<img alt="Mrs. Petalita" height="35" src="img/bears/Spirit_Bear.png" width="44"/> <b><a href="mrs-petalita.html">Mrs. Petalita</a></b>
</p>
</td></tr>
<tr>
<th class="NavCategory">Traveling Bears
</th>
<td class="NavLinks NavLinksBasicEven"><img alt="Leon" height="35" src="img/bears/Sun_Bear.png" width="44"/> <b><a href="leon.html">Leon</a></b> • <img alt="Jelly Ant Queen" height="35" src="img/bears/Gummy_Bear.png" width="44"/> <b><a href="jelly-ant-queen.html">Jelly Ant Queen</a></b> • <img alt="Santa Claws" height="35" src="img/bears/Bee_Bear.png" width="44"/> <b><a href="santa-claws.html">Santa Claws</a></b>
</td></tr>
<tr>
<th class="NavCategory">Other
</th>
<td class="NavLinks NavLinksBasicOdd"><img alt="Blessed Cobalt Captain Bee" height="35" src="img/Gifted_Bucko_Bee.png" width="35"/> <b><a href="blessed-cobalt-captain-bee.html">Blessed Cobalt Captain Bee</a></b> • <img alt="Blessed Crimson Captain Bee" height="35" src="img/Gifted_Riley_Bee.png" width="35"/> <b><a href="blessed-crimson-captain-bee.html">Blessed Crimson Captain Bee</a></b> • <img alt="Nectar Bee" height="35" src="img/Honey_Bee_(NPC).png" width="35"/> <b><a href="nectar-bee-npc.html">Nectar Bee</a></b>
<p><span typeof="mw:File"><a href="chicken.html"><img alt="Apiarist's Veil" data-image-key="Beekeeper%27s_Mask.png" data-image-name="Beekeeper's Mask.png" data-relevant="1" height="35" src="img/Beekeeper's_Mask.png" width="35"/></a></span> <b><a href="chicken.html">Chicken</a></b> • <img alt="Silly Bee" height="35" src="img/Bubble_Bee_Man.png" width="35"/> <b><a href="silly-bee.html">Silly Bee</a></b>
</p>
</td></tr></tbody></table>

