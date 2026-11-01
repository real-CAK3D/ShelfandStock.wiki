# Real Product Labels

Tap **＋ › 📷 Scan** and point the camera at a barcode. Shelf & Stock looks the product up in **Open Food Facts**, the free open database of real product labels, and fills in the name, brand, size and photo, plus:

- a **Nutrition Facts** panel in the familiar FDA style,
- the **Nutri-Score** (A–E) and NOVA processing group,
- **allergens** and the ingredient list.

**🏷️ Labels** searches products by name (in the Android app). You can also type the barcode digits by hand. The built-in catalog of 200+ foods works fully offline.

## How scanning works (and why some things weren't found)
Scanner apps do two separate jobs, and Shelf & Stock does both the same free way:

1. **Reading the barcode.** In the Android app, **Scan** opens Google's own barcode scanner (the one most scanner apps use): any angle, glare, curved bags. **Snap** reads barcodes in photos with Google's ML Kit too. In a browser it uses ZXing, set to try harder (resized, higher contrast, rotated).
2. **Knowing what the product is.** There is no single free list of every barcode; big apps pay for commercial databases or build their own. Shelf & Stock checks, in order:
   - your **household's own barcode list**: anything anyone here named before (shared over Household sync)
   - **Open Food Facts**, then **Open Pet Food Facts**, **Open Products Facts** (household items) and **Open Beauty Facts**
   - **UPCitemdb** (free, 100 lookups a day; Android app only)

If none of them knows it, the app reads the **name off the package** ("PIG EARS" → Pig Ears) and you name it once. From then on every phone in the house knows that barcode.

## Snap: live camera, front, barcode and date
- **🎥 Live camera** reads the barcode while you point, and shows what the app thinks it is *before* you take the picture. Tap **Use this**, or take the photo.
- Up to three photos of the same thing (front, barcode, date label; tap ＋ to add another). It reads the barcode from whichever photo has it, the **best-by date** off the label (`Best By 07/28/2027`, `2027 Sep 03`, `EXP 11/27`), and the brand, kind and size from the product.
