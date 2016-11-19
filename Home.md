Documentation for Kala, the Opensource Android (and possibly iOS, Universal Windos, Windows 8.1 and WinPhone 8.1) openHAB client.


# Screen Size
Columns / Rows

> CreateGrid(5, 3);

# Numeric "Widget"
First two integers are column / row in grid, Heading, min in range, max in range, value, subtext, icon file.
Negative range values are supported.

> CreateNumeric(0, 0, "Temperature", 10, 20, 10, "Degrees", "ic_opacity_white_48dp");

> CreateNumeric(1, 0, "Humidity", 10, 50, 20, "Percent", "ic_opacity_white_48dp");

> CreateNumeric(2, 0, "Humidity", -50, 50, 0, "Percent", "ic_opacity_white_48dp");

> CreateNumeric(3, 0, "CO", -100, 0, -25, "PPM", "ic_blur_on_white_48dp");

> CreateNumeric(4, 0, "Smoke", -100, 100, 100, "PPM", "ic_blur_on_white_48dp");


# Dimmer "Widget"

First two integers are column / row in grid, Heading, value in %. Range is 0 to 100, icon file
> CreateDimmer(0, 1, "Dimmer", "0", "%", "ic_wb_incandescent_white_48dp");

> CreateDimmer(1, 1, "Dimmer", "25", "%", "ic_wb_incandescent_white_48dp");

> CreateDimmer(2, 1, "Dimmer", "50", "%", "ic_wb_incandescent_white_48dp");

> CreateDimmer(3, 1, "Dimmer", "75", "%", "ic_wb_incandescent_white_48dp");

> CreateDimmer(4, 1, "Dimmer", "100", "%", "ic_wb_incandescent_white_48dp");

       
# Switch "Widget"                 
First two integers are column / row in grid, Heading, desires state, (On or Off), icon file

> CreateToggle(0, 2, "Office", Switch.On, "ic_power_settings_new_white_48dp");

> CreateToggle(1, 2, "Hallway", Switch.Off, "ic_power_white_48dp");

# Date / Time "Widget"
Column / row in grid

> CreateDateTime(2, 2);

# Blank "Widget"
column / row in grid

> CreateBlank(4, 2);
