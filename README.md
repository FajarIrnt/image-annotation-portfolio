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

Before exporting, I check each image again:

1. Every visible target object has a box.
2. No box is missing a label, and no label is applied to the wrong object.
3. Boxes are tight to the visible edges, with no large empty margin.
4. Class names match the label guide spelling.
5. Partly hidden and edge-cut objects follow the box rules above.

## Results

The dataset contains 20 annotated images across 9 classes: book, bottle, cup, glasses, laptop, pencil, phone, spoon, and watch.

### What this work shows

- Label guide for 9 classes, each with a "label this / do not label" rule, so borderline objects get the same decision in every image.
- One tight box per object, drawn to the visible edges. Partly hidden objects are boxed on the visible part only; objects cut off by the image edge end at the edge.
- QA check before export: every visible target object has a box, no box is missing a label, and class name spelling is checked against the label guide.

### Gallery

The 11 screenshots in the `screenshots/` folder show 4 scenes. Each scene is shown once in the first group. The same scenes in other Roboflow views are kept in the second group, and the dataset overview is last.

<details open>
<summary>Annotation examples, one per scene (4 images)</summary>

![Book, laptop, and phone boxed in Roboflow](screenshots/roboflow_annotation_example_1.png)

Book, laptop, and phone boxed in Roboflow.

![Bottle boxed in Roboflow, one tight box around the water bottle](screenshots/roboflow_annotation_example_2.png)

Bottle boxed in Roboflow, one tight box around the water bottle.

![Cup and glasses boxed in Roboflow](screenshots/roboflow_annotation_example_3.png)

Cup and glasses boxed in Roboflow.

![Overlapping bottles and cups, each object boxed separately](screenshots/roboflow_annotation_example_5.png)

Overlapping bottles and cups, each object boxed separately.

</details>

<details>
<summary>Same scenes in other Roboflow views (6 images)</summary>

These show the same 4 scenes as above, in Roboflow's classes view or a second annotation view. They are kept here so the full screenshot set stays accessible.

![Cup and glasses, boxes tight to the visible edges](screenshots/roboflow_annotation_example_4.png)

Cup and glasses, boxes tight to the visible edges.

![Laptop, phone, and book with the Roboflow class panel open](screenshots/roboflow_classes_examples_1.png)

Laptop, phone, and book with the Roboflow class panel open.

![Bottle class: a plastic water bottle with one tight bounding box](screenshots/roboflow_classes_examples_2.png)

Bottle class: a plastic water bottle with one tight bounding box.

![Book, laptop, and phone classes on a desk setup](screenshots/roboflow_classes_examples_3.png)

Book, laptop, and phone classes on a desk setup.

![Cup and glasses classes on a cafe table](screenshots/roboflow_classes_examples_4.png)

Cup and glasses classes on a cafe table.

![Bottle and cup classes: three water bottles behind white cups](screenshots/roboflow_classes_examples_5.png)

Bottle and cup classes: three water bottles behind white cups.

</details>

<details>
<summary>Dataset Overview (1 image)</summary>

![Roboflow Dataset Analytics for the 20-image dataset](screenshots/roboflow_dataset_overview.png)

Roboflow Dataset Analytics for the 20-image dataset, generated Oct 15, 2026. The overview shows 44 annotations across the 9 classes (2.2 per image on average). The distribution is uneven: cup has 19 annotations, bottle 11, and book 5, so a few classes carry most of the boxes. That is a limit of this small practice set, not a balanced training dataset.

</details>

## Limitations

- This is a small practice dataset: 20 images. It shows how I draw boxes and check labels. It is not a production dataset and it is not large enough to train a model on its own.
- The class distribution is uneven: of the 44 annotations, cup has 19, bottle 11, and book 5. A 20-image practice set like this is not a balanced training dataset.
- The images come from a small set of scenes, so the classes do not cover many angles, lighting conditions, or backgrounds.
- I annotated and checked the images myself. There was no second reviewer and no measured agreement or accuracy score.

## Tools

Roboflow.

## Contact

Fajar Irianto — GitHub: https://github.com/FajarIrnt | LinkedIn: https://www.linkedin.com/in/fajar-irianto-1a790a349
