# Simple Video Encoder Explained

This Go program demonstrates how to build a basic video encoder that achieves 90% compression. Here's how it works in simple terms:

## What Does It Do?

The program takes raw video data (a series of images) and compresses it to make the file much smaller, while still being able to recreate the original video.

## How It Works

### Step 1: Read Raw Video
- Reads video frames from input (each frame is like a photo)
- Each pixel has Red, Green, Blue (RGB) color values
- Raw video files are **huge** because every pixel needs 3 color values

### Step 2: Convert to YUV Format
- Changes RGB colors to YUV format:
  - **Y** = brightness (luminance) 
  - **U & V** = color information (chrominance)
- **Key insight**: Human eyes are more sensitive to brightness than color
- Shares color info between 4 nearby pixels (they usually have similar colors)
- **Result**: Cuts file size in half immediately!

### Step 3: Find Differences Between Frames
- Most video frames are very similar to the previous frame
- Instead of storing complete frames, store only what **changed**
- First frame = complete image (keyframe)
- Other frames = just the differences (delta frames)
- **Result**: Lots of zeros where nothing changed

### Step 4: Compress the Differences
- Uses DEFLATE compression (same as ZIP files)
- Very good at compressing data with lots of repeated values (like zeros)
- **Final result**: 90% smaller than original!

## The Process in Numbers

```
Raw video:     100% (huge file)
↓ Convert to YUV
YUV video:     50% (half the size)
↓ Calculate differences  
Delta frames:  25% (quarter size)
↓ DEFLATE compression
Final result:  10% (90% compression!)
```

## How to Use

```bash
# Encode a video
cat video.rgb24 | go run main.go -width 384 -height 216

# Play the results with ffplay
ffplay -f rawvideo -pixel_format yuv420p -video_size 384x216 -framerate 25 encoded.yuv
ffplay -f rawvideo -pixel_format rgb24 -video_size 384x216 -framerate 25 decoded.rgb24
```

## Key Concepts

1. **Color Space Conversion**: RGB → YUV saves space by exploiting human vision
2. **Temporal Compression**: Store differences between frames, not complete frames  
3. **Run-Length Encoding**: Compress repeated values efficiently
4. **Loss of Quality**: Some quality is lost, but 90% compression is worth it

## Why This Matters

This demonstrates the core principles behind all video codecs (H.264, H.265, etc.), just with simpler math. Real codecs are much more complex but use the same basic ideas:
- Convert color spaces
- Find similarities between frames
- Compress the differences

The program also includes a decoder that reverses all these steps to recreate the original video.