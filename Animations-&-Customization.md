# Animations & Customization

## Animated Blobs

Create continuously morphing organic blobs using the `Blob.animatedRandom` constructor:

```dart
import 'package:flutter/material.dart';
import 'package:blob_flutter/blob_flutter.dart';

class AnimatedBlobExample extends StatelessWidget {
  const AnimatedBlobExample({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Blob.animatedRandom(
        size: 200,
        edgesCount: 6,
        minGrowth: 4,
        loop: true,
        duration: const Duration(milliseconds: 1000),
        styles: BlobStyles(
          color: Colors.teal,
          fillType: BlobFillType.fill, // Use BlobFillType.stroke for outlined blobs
        ),
      ),
    );
  }
}