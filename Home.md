Documentation for Kala, the Opensource Android (and possibly iOS, Universal Windos, Windows 8.1 and WinPhone 8.1) openHAB client.


# Screen Size

> sitemap Kala label="Office {kala:true}"
> {
>  Text label="Office {sx=5,sy=3}"
>  {
>  }
> }

sx and sy refer to number of rows and columns of page(tab) (SizeX and SizeY)


# Numeric "Widget"
First two integers are column / row, in grid, Heading, min in range, max in range, value, subtext, icon file.
Negative range values are supported.

> Frame label="widget=numeric,px=0,py=0,heading=Temperature,min=10,max=20,value=10,unit=Degrees,icon=ic_opacity_white_48dp}"
> Frame label="{widget=numeric,px=1,py=0,heading=Humidity,min=10,max=50,value=20,unit=Percent,icon=ic_opacity_white_48dp}"
> Frame label="{widget=numeric,px=2,py=0,heading=Humidity,min=-50,max=50,value=0,unit=Percent,icon=ic_opacity_white_48dp}"
> Frame label="{widget=numeric,px=3,py=0,heading=CO,min=-100,max=0,value=-25,unit=PPM,icon=ic_blur_on_white_48dp}"
> Frame label="{widget=numeric,px=4,py=0,heading=Smoke,min=-100,max=100,value=100,unit=PPM,icon=ic_blur_on_white_48dp}"

# Dimmer "Widget"

First two integers are column / row in grid, Heading, value in %. Range is 0 to 100, icon file
> Frame label="{widget=dimmer,px=0,py=1,heading=Dimmer,value=0,unit=%,icon=ic_wb_incandescent_white_48dp}"
> Frame label="{widget=dimmer,px=1,py=1,heading=Dimmer,value=25,unit=%,icon=ic_wb_incandescent_white_48dp}"
> Frame label="{widget=dimmer,px=2,py=1,heading=Dimmer,value=50,unit=%,icon=ic_wb_incandescent_white_48dp}"
> Frame label="{widget=dimmer,px=3,py=1,heading=Dimmer,value=75,unit=%,icon=ic_wb_incandescent_white_48dp}"
> Frame label="{widget=dimmer,px=4,py=1,heading=Dimmer,value=100,unit=%,icon=ic_wb_incandescent_white_48dp}"
       
# Switch "Widget"                 
First two integers are column / row in grid, Heading, desires state, (On or Off), icon file

> Frame label="{widget=toggle,px=0,py=2,heading=Office,value=Switch.On,icon=ic_power_settings_new_white_48dp}"
> Frame label="{widget=toggle,px=1,py=2,heading=Office,value=Switch.Off,icon=ic_power_settings_new_white_48dp}"

# Date / Time "Widget"
Column / row in grid

> Frame label="{widget=clock,px=2,py=2,sx=2,sy=1}"
sx and sy refer to size to stretch widget across (SizeX / SizeY)

# Blank "Widget"
> Frame label="{widget=blank,px=4,py=2}"


# Sample Sitemap
`sitemap Kala label="Office {kala:true}"`
`{`
	`Text label="Office {sx=5,sy=3}"`
	`{`
		`Frame label="{widget=numeric,px=0,py=0,heading=Temperature,min=10,max=20,value=10,unit=Degrees,icon=ic_opacity_white_48dp}"`
        `Frame label="{widget=numeric,px=1,py=0,heading=Humidity,min=10,max=50,value=20,unit=Percent,icon=ic_opacity_white_48dp}"`
        `Frame label="{widget=numeric,px=2,py=0,heading=Humidity,min=-50,max=50,value=0,unit=Percent,icon=ic_opacity_white_48dp}"`
        `Frame label="{widget=numeric,px=3,py=0,heading=CO,min=-100,max=0,value=-25,unit=PPM,icon=ic_blur_on_white_48dp}"`
        `Frame label="{widget=numeric,px=4,py=0,heading=Smoke,min=-100,max=100,value=100,unit=PPM,icon=ic_blur_on_white_48dp}"`
		
		`Frame label="{widget=dimmer,px=0,py=1,heading=Dimmer,value=0,unit=%,icon=ic_wb_incandescent_white_48dp}"`
		`Frame label="{widget=dimmer,px=1,py=1,heading=Dimmer,value=25,unit=%,icon=ic_wb_incandescent_white_48dp}"`
		`Frame label="{widget=dimmer,px=2,py=1,heading=Dimmer,value=50,unit=%,icon=ic_wb_incandescent_white_48dp}"`
		`Frame label="{widget=dimmer,px=3,py=1,heading=Dimmer,value=75,unit=%,icon=ic_wb_incandescent_white_48dp}"`
		`Frame label="{widget=dimmer,px=4,py=1,heading=Dimmer,value=100,unit=%,icon=ic_wb_incandescent_white_48dp}"`
		
		`Frame label="{widget=toggle,px=0,py=2,heading=Office,value=Switch.On,icon=ic_power_settings_new_white_48dp}"`
		`Frame label="{widget=toggle,px=1,py=2,heading=Office,value=Switch.Off,icon=ic_power_settings_new_white_48dp}"`

		`Frame label="{widget=clock,px=2,py=2,sx=2,sy=1}"`
		
		`Frame label="{widget=blank,px=4,py=2}"`
	`}`
`}`