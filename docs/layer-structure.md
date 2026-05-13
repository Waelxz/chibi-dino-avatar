# Diabo the Dino - SVG Layer Structure

Based on `diabo_final.svg` - Last updated: 2026-05-13

## Layer Groups (from bottom to top)

### Base Layers
| Layer ID | Label | Description |
|----------|-------|-------------|
| layer5 | spikes_tail | Tail spikes (3 parts: spike_tail_1, spike_tail_2, spike_tail_3) |
| g114 | tail | Main tail shape + tail shadow |
| layer4 | right_arm | Right arm shape + shadow |
| layer3 | left_arm | Left arm shape + shadow |
| g4 | left_leg | Left leg shape + shadows |
| g3 | right_leg | Right leg shape + shadows |
| g113 | body | Main body + belly oval |
| layer2 | spikes_head | Head spikes (3 parts: spike_head_1, spike_head_2, spike_head_3) |
| g112 | head | Head shape + neck shadow + nose shadows |

### Facial Features (eyes)
| Layer ID | Label | Description |
|----------|-------|-------------|
| layer6 | left_eye_white | Left eye sclera |
| layer7 | left_pupil | Left eye pupil |
| layer11 | right_eye_white | Right eye sclera |
| layer8 | right_pupil | Right eye pupil |
| layer9 | left_eyebrow | Left eyebrow |
| layer10 | right_eyebrow | Right eyebrow |
| layer1 | spike_body | Body spike |

### Eyelids (for expressions)
| Layer ID | Label | Description |
|----------|-------|-------------|
| layer16 | right_eyelid_half | Half-closed right eye |
| layer15 | left_eyelid_half | Half-closed left eye |
| layer13 | right_eyelid_closed | Fully closed right eye |
| layer14 | left_eyelid_closed | Fully closed left eye |

### Mouth Variations (toggle visibility for expressions)
| Layer ID | Label | File Reference | Description |
|----------|-------|----------------|-------------|
| g19 | mouth_smile | - | Happy smile with teeth outline |
| g31 | mouth_open | mouth_open.PNG | Standard open mouth |
| g31-4 | mouth_open_big | mouth_open_big.PNG | Wide open mouth (excited/yelling) |
| g49 | mouth_open_small_o | mouth_open_small_o.PNG | Small O shape (surprise) |
| g51 | mouth_closed | mouth_closed.PNG | Simple closed line |
| layer20 | mouth_smile_closed | mouth_smile_closed.PNG | Closed smile |
| layer19 | mouth_smirk | mouth_smirk.PNG | Side smirk |
| layer17 | mouth_sad_worried | mouth_sad.worried.PNG | Worried/sad expression |
| layer18 | mouth_sad_small | mouth_sad_small.PNG | Small sad mouth |

## File Naming Convention
All mouth variations use `mouth_<variation>.PNG` format in `C:\Users\wael\Desktop\BIGDATA\dicascade\`

## Usage
Toggle layer visibility in Inkscape to create different expressions. Only one mouth layer should be visible at a time.
