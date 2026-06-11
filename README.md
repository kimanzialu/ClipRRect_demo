ClipRRect (Clip Rounded Rectangle) is a Flutter widget that clips its child into a rounded rectangular shape by cutting off the corners. It clips any widget including images, buttons, containers, and cards.

BorderRadius on a Container only rounds the box around the content, the widget inside stays sharp. ClipRRect actually cuts the widget itself into the rounded shape.

 Attributes:

1. borderRadius: BorderRadius.circular()
Rounds all four corners equally.

2. borderRadius: BorderRadius.only()
Rounds only specific corners.

3. clipBehavior: Clip.hardEdge
Controls how the clipping edge is rendered. Clip.hardEdge is faster but produces slightly rougher edges compared to the default while Clip.antiAlias renders smoother edges.

How to Run

1. Clone the repository
2. Add four images named image1.jpg, image2.jpg, image3.jpg, image4.jpg into the assets folder
3. Run flutter pub get
4. Run flutter run

Final Work Screenshot

<img width="325" height="498" alt="image" src="https://github.com/user-attachments/assets/a87cdf47-3d5a-42da-b113-785dd8adee28" />
