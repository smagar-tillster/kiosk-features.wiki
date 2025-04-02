## Force print for an Order Total Threshold

- FE logic to identify if order total is > 35€ and then force print receipt in that case.
- Kiosk will go offline if printer is not healthy → `kiosk.suppressOffline.printer` → Default on FE
- `ui.kiosk.receipts.receiptOptionByOrderTotal.enabled = true` → This is main feature that enables behavior for a configured threshold amount.
- `ui.kiosk.receipts.receiptOptionByOrderTotal.receiptOptionDisplayRule` → Configure the threshold amount.
- `ui.kiosk.receipts.noReceipt.enabled` → Displays no receipt option.