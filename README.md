# Image Annotation Portfolio — Everyday Objects

I annotated 20 images of everyday objects in Roboflow and assigned each object to one of 9 classes.

## Problem / Task

Object detection models learn from labeled examples. The task was to draw a bounding box around each visible target object and give it the correct class name, the same way for every image.

## Method

1. Collected images for annotation practice.
2. Uploaded the images to Roboflow.
3. Drew bounding boxes around visible target objects.
4. Assigned class labels to annotated objects.
5. Reviewed the annotations for consistency before export.

### Label Guide

The 9 classes in this dataset:

| Class | Label this | Do not label |
|---|---|---|
| `book` | A book, open or closed | Loose paper, a box shaped like a book |
| `bottle` | A bottle with a neck and cap or opening | A cup or glass |
| `cup` | A cup or mug used for drinking | A bottle |
| `glasses` | Eyeglasses or sunglasses | A single lens or a glasses case |
| `laptop` | A laptop, open or closed | A desktop monitor or a tablet |
| `pencil` | A pencil | A pen or a marker |
| `phone` | A mobile phone | A tablet or a laptop screen |
| `spoon` | A spoon | A fork or a knife |
| `watch` | A wristwatch | A wall clock |

### Bounding Box Rules

- Draw the box tight to the visible edges of the object. Leave as little empty space inside the box as possible.
- Give each object its own box. Two objects of the same class get two boxes, not one box around both.
- If an object is partly hidden, box only the part that is visible.
- If an object is cut off by the image edge, end the box at the image edge.
- Do not box reflections, shadows, or pictures of objects printed on other items.
- Use the same class name spelling in every image.

### QA Check Before Export

Before export I checked each image again:

- Every visible target object has a box.
- No box is missing a class label.
- Boxes sit tight to the object edges, with no large empty margin.
- Class names match the Label Guide above, with no duplicate or misspelled names.
- Overlapping objects each have their own box.

## Results

- 20 images annotated.
- 9 object classes used: `book`, `bottle`, `cup`, `glasses`, `laptop`, `pencil`, `phone`, `spoon`, `watch`.
- Annotations checked for consistent class names and box placement before export.

### Annotation Examples

![Annotated Image 1](screenshots/roboflow_annotation_example_1.png)

![Annotated Image 2](screenshots/roboflow_annotation_example_2.png)

![Annotated Image 3](screenshots/roboflow_annotation_example_3.png)

## Limitations

- This is a small practice dataset: 20 images. It shows how I draw boxes and check labels. It is not large enough to train a usable detection model.
- The images cover 9 everyday object classes only. Objects outside those classes were not labeled.
- I annotated and checked the data myself, so there was no second annotator to compare against.

## Tools

- Roboflow
- GitHub

## Contact

Fajar Irianto — GitHub: https://github.com/FajarIrnt | LinkedIn: https://www.linkedin.com/in/fajar-irianto-1a790a349
