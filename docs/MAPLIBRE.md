# MapLibre GL JS Integration

This running page now supports MapLibre GL JS as an alternative to Mapbox GL JS, which can help reduce API costs by using free OpenStreetMap-based tiles.

## How to Switch to MapLibre

1. Open `src/utils/const.ts`
2. Change `MAP_TILE_VENDOR` from `'mapbox'` to `'maplibre'`:

```typescript
export const MAP_TILE_VENDOR = 'maplibre';
```

## MapLibre Features

- **No API Token Required**: Uses free OpenStreetMap-based tiles
- **Cost Effective**: Eliminates Mapbox API usage charges
- **Open Source**: Community-driven alternative to Mapbox GL JS
- **Same Functionality**: All existing features work the same way

## Available Map Styles

When using MapLibre, the following map styles are available:

- `'osm-bright'`: Standard OpenStreetMap style (light theme)
- `'osm-dark'`: Dark theme using CartoDB dark tiles
- `'positron'`: Minimal light theme using CartoDB positron tiles

## Theme Support

MapLibre automatically switches between light and dark themes:

- **Light Theme**: Uses `'positron'` style (minimal CartoDB light tiles)
- **Dark Theme**: Uses `'osm-dark'` style (CartoDB dark tiles)

## Limitations

- **Chinese Language Support**: MapLibre doesn't support the Chinese language localization plugin that Mapbox provides
- **Raster Tiles**: Uses raster tiles instead of vector tiles, which may have slightly different performance characteristics

## Technical Details

The integration:

- Adds MapLibre GL JS as a dependency
- Extends the existing map provider configuration
- Maintains full backward compatibility with Mapbox
- Uses the same React Map GL component
- Automatically handles theme switching

## Performance

MapLibre with OpenStreetMap tiles typically provides:

- Faster initial load times (no API token validation)
- Good global coverage
- Reliable performance for most use cases
- Lower bandwidth usage compared to some vector tile implementations

## Switching Back

To switch back to Mapbox, simply change `MAP_TILE_VENDOR` back to `'mapbox'` in `src/utils/const.ts`.