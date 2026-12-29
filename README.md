# Coffee Order System

A Windows Forms learning project for recording coffee orders. The application
collects a customer name, roast, cup size, temperature, sugar, and creamer,
then displays the order and submission time in a grid.

## Requirements and setup

- Windows with .NET Framework 4.8.
- Visual Studio 2022 with the **.NET desktop development** workload and the
  .NET Framework 4.8 targeting pack.

Open `Assignment 3.3.sln` in Visual Studio, build the solution, and run it
with F5. Alternatively, in a Visual Studio Developer Command Prompt:

```bat
msbuild "Assignment 3.3.sln" /p:Configuration=Release
"bin\Release\Assignment 3.3.exe"
```

The project uses C#, Windows Forms, and the .NET Framework 4.8 libraries; it
does not require a database or third-party packages. `App.config` specifies
the target runtime.

## Usage

1. Select **Add Coffee**, enter a customer name, and choose each option.
2. Select **Submit** to add the order to the grid.
3. Select an order and choose **Delete Coffee**, then confirm deletion.

Orders exist only while the application is open. There is no editing,
persistence, payment, pricing, or total calculation. Consequently there are
no pricing calculations to validate; a price list and pricing rules must be
defined before implementing them.

## Verification

The GitHub Actions workflow builds the solution on Windows. There is no
automated test project yet. On Windows, manually check that:

- Blank or whitespace-only names are rejected and a valid name is trimmed.
- The first and last choices in each dropdown appear correctly in the grid,
  and separately submitted orders have their own submission times.
- Deleting with no order selected is handled, cancelling deletion preserves the
  order, and confirming deletes the selected order.
- Orders disappear after the application is closed.

## Repository and asset audit

- The four `- Copy.cs` files were byte-for-byte identical to the corresponding
  original C# files before cleanup. They were not included by the project and
  have been removed; the solution and its project references are unchanged.
- The saved Pngtree HTML page and its `_files` directory are not used by the
  project. They are retained as possible provenance evidence, not application
  dependencies. The four `saved_resource` HTML files within that directory are
  byte-identical.
- `Assignment 4.1v2 Recording - Copy.mp4` is byte-identical to
  `Assignment 4.1v2 Recording.mp4`. The recordings and ZIP are retained as
  historical material, not build dependencies.
- The loose coffee images have different file hashes; filenames alone do not
  establish that they are duplicates. The two similarly named Pngtree images
  also have different hashes and dimensions. Visual variants may still depict
  the same artwork.
- The saved page identifies a [Pngtree background](https://pngtree.com/freebackground/coffee-order-menu-pattern-background_1081450.html).
  The origins and licenses of the loose images and the images embedded in
  `Form1.resx` have not been verified. The designer uses embedded images for
  the form, order panel, and submit button. Watermarks and redistribution
  rights have not been verified either. Do not redistribute the artwork or a
  build containing it until the owner confirms permissions and any attribution
  requirements, or approves properly licensed replacements. Existing artwork
  remains unchanged pending that review.
