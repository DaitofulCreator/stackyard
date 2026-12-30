# Stackyard

A small warehouse inventory manager with an interactive rack map. The complete app lives in `index.html`, including the icons, illustrations and DM Sans font. No package installation or build step is required.

## Start using it

1. Download this repository and open `index.html` in a modern browser, or serve the repository root with a static web server.
2. Explore **Demo warehouse** with 32 sample items. Open the warehouse menu and choose **My warehouse** for an empty inventory.
3. Open **Workspace settings** to set your warehouse name, initials and unit limit per bin.
4. Choose **Receive stock**, enter a new SKU or select an existing one, then confirm the quantity and bin.

## Daily operations

- **Inventory** lets you search by item, SKU or bin and filter by stock level or rack. Select an item to receive, dispatch, move or correct stock.
- **Storage** shows four racks of 12 bins each. Each stocked SKU occupies one bin. Transfers move the entire quantity. Dispatching the last unit releases the bin.
- **Activity** records changes with a timestamp and the resulting balance in the CSV.
- **Export** downloads a CSV for the current view. Inventory and activity exports respect active filters and searches.

## Data storage

Records use local browser storage. They do not sync to GitHub or between devices. Use the same browser profile and site address each time. Local file storage behavior varies by browser, so a stable web address is preferable for regular use.

Clearing site data can erase your records. Export regularly and keep private inventory files outside this repository. CSV export is one-way.

## Font

DM Sans is bundled under the SIL Open Font License 1.1. The license text is included in `index.html`.
