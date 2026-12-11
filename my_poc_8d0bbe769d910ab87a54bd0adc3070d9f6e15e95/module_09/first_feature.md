# 🥇 My first feature

The first slice of my backlog's most valuable feature: listings, offered or asked for, that anyone can take.

## 📋 My listings

```csv
id,side,what,description,when,price,unit,by,taken_by
s7,offer,STAT 101 exercise help,Post my stats exercise with my attempt for peer review,Wed 18:00,5,dollars,Maya,
s8,request,STAT 101 exercise help,Need help on stats exercise where I'm stuck,Wed 18:00,7,dollars,Maya,
s9,offer,Peer matching service,AI powered match based on course and topic,Thu 09:00,2,dollars,Alex,
s10,request,Peer matching service,Want AI to match me with a peer who passed same class,Thu 09:00,1,dollars,Sam,
s11,request,Walkthrough confirmation,Need a peer to confirm a 20 minute walkthrough time,Fri 14:00,1,minutes,Jordan,
```
{: .dataset #listing }

[My listings](#)
{: .datagrid source="listing" #my_list columns="what, side, when, price, unit, by, taken_by" height="230" }

[One listing](#)
{: .form master="my_list" #one_listing editable="true" title="📝 One listing — pick it in the list" }

## 🧪 My proof

```gherkin
Feature: My first feature
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::
    Then I see its listings
    :::python
    assert self.list.row_count > 0, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    takers: list = [str(t or "").strip() for t in self.list.source.values("taken_by")]
    assert takers, "your list is empty — ask Bill for your listings, page 2"
    assert "" in takers, "every listing is taken already"
    self.list.select(takers.index("") + 1)
    :::
    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::
    Then it is taken
    :::python
    assert str(self.list.row.taken_by or "").strip(), "the listing is still open — your button wrote no name (signed in?)"
    :::
```
{: .feature #feature_01 visible="true" status="pending" }

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }