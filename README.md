# Lost Saga Assets

Static image assets for the [Lost Saga Database](https://github.com/rifadev26/lostsaga-database) project.

This repository only contains extracted game images. It is kept separate from the main repository so the website repository stays lightweight and the assets can be served through a free CDN.

## Structure

```
images/
  LSK/        # Korea LS
  RUBY/       # RUBY LS
  EXOTIC/     # EXOTIC REBORN
  THAILAND/   # THAILAND LS
  REBIRTH/    # REBIRTH LS
```

## CDN Usage

Assets are served via [jsDelivr](https://www.jsdelivr.com):

```
https://cdn.jsdelivr.net/gh/rifadev26/lostsaga-assets@main/images/{server}/{...path}
```

Example:

```
https://cdn.jsdelivr.net/gh/rifadev26/lostsaga-assets@main/images/LSK/heroes/001/icon_m.png
```

## Updating assets

Run the parser in the main `lostsaga-database` repository. It now writes image output to this repository and stores CDN URLs in the data JSON files.
