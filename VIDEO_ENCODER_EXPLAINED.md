# Simple Video Encoder Explained

This Go program demonstrates how video compression works by building a basic video encoder from scratch. It achieves 90% compression using simple techniques!

## What Does This Program Do?

This program takes raw video data and compresses it to make the file size much smaller, just like how YouTube or Netflix compress videos before sending them to you.

## The Compression Journey

### 1. Starting Point: Raw Video (RGB24)
- **What it is**: Each pixel has 3 values - Red, Green, and Blue (RGB)
- **Problem**: This takes up A LOT of space!
- **Example**: A single 384×216 frame = 248,832 bytes

### 2. First Step: Convert to YUV420 Format
- **What happens**: Convert colors from RGB to YUV
  - **Y** = Brightness (how light or dark)
  - **U & V** = Color information
- **The trick**: Human eyes notice brightness changes more than color changes
- **Smart move**: Store full brightness for every pixel, but share color info between 4 pixels
- **Result**: 50% smaller! (Only uses half the space)

### 3. Second Step: Delta Encoding
- **What happens**: Instead of storing each frame completely, store only what changed
- **The trick**: Most pixels don't change much between frames
  - First frame (keyframe): Store everything
  - Other frames: Store only the differences
- **Example**: If a pixel was 100 and becomes 102, just store +2
- **Result**: Lots of zeros (no change) which compress well!

### 4. Third Step: Run Length Encoding (RLE)
- **What happens**: Count repeated values
- **Example**: Instead of storing "0,0,0,0,0", store "5 zeros"
- **Why it works**: Video deltas have many repeated zeros
- **Result**: About 75% compression

### 5. Final Step: DEFLATE Compression
- **What happens**: Apply a general-purpose compression algorithm
- **Think of it like**: ZIP compression for the video data
- **Result**: 90% compression achieved! 🎉

## The Decoding Process

To play the video back:
1. Decompress with DEFLATE
2. Add deltas back to recreate full frames
3. Convert YUV back to RGB
4. Display the video!

## Key Insights

1. **Trade-offs**: We lose some color detail but save 90% space
2. **Speed**: Encoding is slow (analyzing data), decoding is fast (just reversing steps)
3. **Temporal compression**: Using frame differences is powerful for video
4. **Human perception**: We can compress color more than brightness

## Real-World Comparison

- **This encoder**: 90% compression with simple techniques
- **Modern codecs (H.264, H.265)**: 99.9%+ compression with complex math
- **Why the difference?**: Modern codecs use motion prediction, better color spaces, and hardware acceleration

## Running the Code

```bash
# Encode a raw video
cat video.rgb24 | go run main.go -width 384 -height 216

# Play the encoded YUV video
ffplay -f rawvideo -pixel_format yuv420p -video_size 384x216 -framerate 25 encoded.yuv

# Play the decoded RGB video
ffplay -f rawvideo -pixel_format rgb24 -video_size 384x216 -framerate 25 decoded.rgb24
```

## The Big Picture

This simple encoder shows that video compression is really about:
1. **Removing redundancy**: Don't store what hasn't changed
2. **Exploiting human perception**: Compress what we don't notice as much
3. **Smart data organization**: Arrange data to be more compressible

While modern video codecs are much more complex, they build on these same fundamental ideas!