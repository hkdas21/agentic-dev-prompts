# Crop an image to one element

Crop `{input_path_name}` so that it shows only `{description_of_object_to_crop}`. Save the result as `{cropped_path_name}`.

## Before you start

You must be able to see the image. If you cannot view it, stop and say so – do not guess.

## Method

1. **Read the image size.** Use an image metadata tool (for example the `image-processing` MCP server) to get the width and height in pixels.

2. **Lay a 5×5 grid over the image.** Number rows 1–5 from top to bottom and columns 1–5 from left to right. Name each cell `R{row}C{column}` – see the reference grid below.

3. **Find the object's edges.**
   - **Top-left cell:** the cell that holds the object's highest *and* leftmost point. Look for the outermost pixel of the object, not its centre.
   - **Bottom-right cell:** the cell that holds the object's lowest *and* rightmost point.
   - If the object only touches or comes close to a neighbouring cell, include that cell too. It is better to crop slightly wide than to cut the object off.
   - **Check yourself:** describe in one line what you can see in each of the two cells you picked. If the description does not match the object, choose again.

4. **Convert cells to pixels.**
   - `cell_width = image_width / 5`
   - `cell_height = image_height / 5`
   - `left = (top_left_column − 1) × cell_width`
   - `top = (top_left_row − 1) × cell_height`
   - `right = bottom_right_column × cell_width`
   - `bottom = bottom_right_row × cell_height`
   - `width = right − left`
   - `height = bottom − top`

   Round to whole pixels.

5. **Crop.** Crop the image with `left`, `top`, `width` and `height`, and save it to `{cropped_path_name}`.

6. **Confirm.** Open the cropped image and check that the whole object is visible. If any part is cut off, widen the cell range by one in that direction and crop again.

## Reference grid

|        | C1 (left) | C2 | C3 (centre) | C4 | C5 (right) |
|--------|-----------|----|-------------|----|------------|
| **R1** (top)    | R1C1 | R1C2 | R1C3 | R1C4 | R1C5 |
| **R2**          | R2C1 | R2C2 | R2C3 | R2C4 | R2C5 |
| **R3** (middle) | R3C1 | R3C2 | R3C3 | R3C4 | R3C5 |
| **R4**          | R4C1 | R4C2 | R4C3 | R4C4 | R4C5 |
| **R5** (bottom) | R5C1 | R5C2 | R5C3 | R5C4 | R5C5 |

Example: an object whose top-left corner is in `R2C2` and bottom-right corner is in `R3C4` on a 1500 × 1000 image gives `left = 300`, `top = 200`, `right = 1200`, `bottom = 600`, so `width = 900` and `height = 400`.

## Example parameters

```
{input_path_name} = ".results/screens/trip-list.png"
{cropped_path_name} = ".results/screens/cropped-trip-list-pagination.png"
{description_of_object_to_crop} = "the pagination controls under the table"
```
