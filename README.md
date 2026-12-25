# Shape-Aware ASCII

Code becomes art.

Most ASCII renderers pick a character by brightness alone, treating glyphs as square pixels. This renderer measures each glyph's actual shape as a 6D vector (ink in six sampling circles), samples the image the same way, and picks the glyph whose form fits the cell. Edges follow contours; faces survive.

Part of Glyph Dojo — ASCII, 3D and AI experiments, built in public.
