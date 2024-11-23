# Show All Layers Extension

This extension makes all layers in the current Inkscape document visible.

## Code Explanation

### Imports and Class Definition

```python
import inkex
import datetime

class ShowAllLayers(inkex.Effect):
    def __init__(self):
        inkex.Effect.__init__(self)
        self.log_file = 'extension_log.txt'
        self.enable_logging = True
```

* `import inkex`: Imports the `inkex` module, which provides the necessary functions for interacting with Inkscape.
* `import datetime`: Imports the `datetime` module, which is used for logging timestamps.
* `class ShowAllLayers(inkex.Effect)`: Defines the extension class, inheriting from `inkex.Effect`.
* * `__init__(self)`: Initializes the extension and sets up logging.


### Main Function (`effect()`)

```puthon
   def effect(self):
        if self.enable_logging:
            with open(self.log_file, 'a') as f:
                f.write(f"--- ShowAllLayers ---\n")
                f.write(f"{datetime.datetime.now()}\n")

        svg = self.document.getroot()

        # Make all layers visible
        self.get_all_layers(svg)

        # Update the SVG document
        self.document.write(self.options.input_file)

        if self.enable_logging:
            with open(self.log_file, 'a') as f:
                f.write('\n\n')
```

* `effect(self)`: This is the main function that is executed when the extension is run.
* * Logs the start of the function call with the extension name and timestamp.
* * Gets the root element of the SVG document (`svg`).
* * Calls the `get_all_layers()` function to make all layers visible.
* * Saves the changes to the SVG document using `self.document.write()`.
* * Logs the end of the function call with a double newline.

### Recursive Layer Traversal (`get_all_layers()`)

```python
    def get_all_layers(self, svg):
        """Recursively finds all layers in the SVG document and sets their visibility."""
        for element in svg:
            if element.get(inkex.addNS('groupmode', 'inkscape')) == 'layer':
                # Get the layer label
                layer_label = element.get(inkex.addNS('label', 'inkscape'))

                # Check if the style attribute exists
                style = element.get('style')
                if style is None:
                    self.print_to_log(f"{layer_label}: No style attribute (assuming invisible)")
                elif 'display:none' in style:
                    self.print_to_log(f"{layer_label}: Invisible")
                else:
                    self.print_to_log(f"{layer_label}: Visible")

                # Make the layer visible
                element.set('style', "display:inline;")

                # Recursively process child elements
                self.get_all_layers(element)
```


