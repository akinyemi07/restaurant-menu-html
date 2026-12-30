# AI-assisted workflow — Project HTML 2

This document records the AI step and the manual review performed for the Savour & Sage menu.

## 1. Prompt used

> Act as an HTML assistant. Generate only the HTML table body rows for a fictional restaurant menu with three sections: Appetizers, Main Courses, and Desserts. Include at least three dishes in each section. The table has four columns in this order: Image, Dish Name, Description, Price. Use a category row with a table header cell spanning all four columns for each section. Each dish row must have four cells. For at least two dishes, include an img element with a local image path and a descriptive alt attribute. For dishes without an image, use a simple text placeholder in the Image cell. Use realistic fictional descriptions and prices in US dollars. Do not generate the table, thead, page layout, CSS, or JavaScript; I will create those myself.

## 2. AI-generated sample rows

The following is the generated table-row content used as the starting point. It is kept separate from the final reviewed HTML so the review is transparent.

```html
<tbody>
  <tr><th colspan="4">Appetizers</th></tr>
  <tr>
    <td><img src="assets/tomato-bruschetta.svg"></td>
    <td>Garden Bruschetta</td>
    <td>Grilled sourdough with tomatoes, basil, and olive oil.</td>
    <td>$8.50</td>
  </tr>
  <tr><td>—</td><td>Roasted Carrot Soup</td><td>Roasted carrots with ginger and coconut cream.</td><td>$7.00</td></tr>
  <tr><td>—</td><td>Crispy Herb Potatoes</td><td>Golden potatoes with rosemary and garlic.</td><td>$6.50</td></tr>
</tbody>
<tbody>
  <tr><th colspan="4">Main Courses</th></tr>
  <tr>
    <td><img src="assets/lemon-herb-salmon.svg"></td>
    <td>Lemon Herb Salmon</td>
    <td>Pan-seared salmon with lemon and dill sauce.</td>
    <td>$19.00</td>
  </tr>
  <tr><td>—</td><td>Wild Mushroom Risotto</td><td>Arborio rice with mushrooms, parmesan, and thyme.</td><td>$16.50</td></tr>
  <tr><td>—</td><td>Grilled Chicken Bowl</td><td>Herb chicken with rice and roasted vegetables.</td><td>$17.00</td></tr>
</tbody>
<tbody>
  <tr><th colspan="4">Desserts</th></tr>
  <tr><td>—</td><td>Vanilla Bean Panna Cotta</td><td>Vanilla cream with berry compote.</td><td>$7.50</td></tr>
  <tr><td>—</td><td>Dark Chocolate Tart</td><td>Chocolate ganache in a cocoa pastry shell.</td><td>$8.00</td></tr>
  <tr><td>—</td><td>Citrus Olive Oil Cake</td><td>Orange and lemon cake with whipped cream.</td><td>$7.00</td></tr>
</tbody>
```

## 3. Review and debugging

I reviewed the generated rows before using them in the page. I made these improvements:

1. **Added descriptive alt text to every dish image.** The initial generated image elements had no alt attribute, which would make the food images less accessible to people using screen readers.
2. **Added semantic table-header attributes.** The category labels now use `scope="colgroup"`, and the four column headings use `scope="col"`, helping assistive technology understand the table structure.
3. **Kept the page structure separate from generated content.** I built the page's `header`, `main`, `section`, `footer`, `table`, and `thead` myself, then inserted and reviewed the menu rows. I also added a caption explaining the currency and allergy reminder.

The final corrected version is in [index.html](index.html).

## 4. Evidence

- [Prompt used](evidence/01-prompt.svg)
- [AI-generated response](evidence/02-ai-response.svg)
- [Corrected code review](evidence/03-corrected-code.svg)

These evidence sheets preserve the exact prompt, a representative AI-generated response, and the reviewed implementation for this checkpoint.
