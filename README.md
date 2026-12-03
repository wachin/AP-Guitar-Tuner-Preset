# AP-Guitar-Tuner-Preset

# AP Guitar Tuner – Custom Tuning Presets

This repository contains a customized `preset.txt` file for **AP Guitar Tuner**, including additional guitar tunings and a standard tuning for the Latin American requinto.

The purpose of this project is to make it easier for musicians to add custom tunings and use AP Guitar Tuner with different stringed instruments.

## 1. Download AP Guitar Tuner

You can download AP Guitar Tuner from Softpedia:

[Download AP Guitar Tuner – Softpedia](http://www.softpedia.com/get/Multimedia/Audio/Other-AUDIO-Tools/AP-Guitar-Tuner.shtml)

![](images/01-main-page.png)

**Important: Use the 64-bit (x64) version only.**

![](images/02-chosse-x64.png)

The 64-bit version is portable and includes several program files, including the `preset.txt` file that stores the available tuning presets:




The 32-bit version has not been tested, so compatibility with this preset file cannot be guaranteed.

## 2. Install the Custom Preset File

The `preset.txt` file is available in this GitHub repository, alongside this `README.md` file.

GitHub repository:

https://github.com/wachin/AP-Guitar-Tuner-Preset

Follow these steps:

1. Download the 64-bit (x64) version of AP Guitar Tuner from Softpedia.
2. Extract the portable program files to a folder on your computer.
3. Download the `preset.txt` file from this repository.
4. Locate the AP Guitar Tuner program folder, where the existing `preset.txt` file is stored.
5. Make a backup of the original `preset.txt` file.
6. Copy the new `preset.txt` file into that folder, replacing the original file.
7. Start AP Guitar Tuner.

You should now see the additional tuning presets in the program's preset list, including **Requinto**.

## 3. Understanding the preset.txt File Format

Each line in `preset.txt` represents one tuning preset.

The format is:

```text
Tuning Name    ID    Note    Octave    Note    Octave    Note    Octave    Note    Octave    Note    Octave    Note    Octave
```

In other words, each preset contains:

- The tuning name.
- A preset ID.
- Six pairs of values, one pair for each string.
- Each pair consists of a note number and an octave value.

The six strings are always arranged from the lowest-pitched string (6th string) to the highest-pitched string (1st string).

### 3.1. Note Number Reference

AP Guitar Tuner represents musical notes using numerical values:

| Note | Number |
|:---:|:---:|
| C | 0 |
| C# | 1 |
| D | 2 |
| D# | 3 |
| E | 4 |
| F | 5 |
| F# | 6 |
| G | 7 |
| G# | 8 |
| A | 9 |
| A# | 10 |
| B | 11 |

These values represent the twelve chromatic notes.

### 3.2. Octave Values

The octave values used in `preset.txt` are internal program values. They are not the same as the octave numbers normally written in musical notation.

The relationship observed in the standard guitar presets is:

| Internal Value | Musical Octave |
|:---:|:---:|
| 0 | 2 |
| 1 | 3 |
| 2 | 4 |

For example:

- `4 0` means E2.
- `9 0` means A2.
- `2 1` means D3.
- `7 1` means G3.
- `11 1` means B3.
- `4 2` means E4.

## 4. The Two Most Important Examples

The following examples show how the standard six-string guitar tuning and the Latin American requinto tuning are represented in `preset.txt`.

### 4.1. Standard Guitar Tuning (Standard E)

The standard guitar tuning is:

**E A D G B E**

In musical notation, from the lowest string to the highest string:

**E2 A2 D3 G3 B3 E4**

The corresponding line in `preset.txt` is:

```text
Standard E (default)    100    4    0    9    0    2    1    7    1    11    1    4    2
```

### 4.2. Latin American Requinto Tuning

The standard tuning used for the Latin American requinto is:

**A D G C E A**

In musical notation, from the lowest string to the highest string:

**A2 D3 G3 C4 E4 A4**

The corresponding line in `preset.txt` is:

```text
Requinto    0    9    0    2    1    7    1    0    2    4    2    9    2
```

### 4.3. Side-by-Side Comparison

| String | Standard Guitar (Standard E) | Latin American Requinto |
|:---:|:---:|:---:|
| 6th | E2 | A2 |
| 5th | A2 | D3 |
| 4th | D3 | G3 |
| 3rd | G3 | C4 |
| 2nd | B3 | E4 |
| 1st | E4 | A4 |

The main difference is that the requinto is tuned a perfect fourth higher than the standard guitar.

This is why the requinto's tuning starts with A instead of E.

## 5. Detailed Explanation of the Standard E Preset

Let's examine the original standard guitar preset:

```text
Standard E (default)    100    4    0    9    0    2    1    7    1    11    1    4    2
```

| Position | Value | Meaning |
|:---|:---:|:---|
| Name | Standard E (default) | Preset name |
| ID | 100 | Preset identifier |
| 6th string – Note | 4 | E |
| 6th string – Octave | 0 | Octave 2 |
| 5th string – Note | 9 | A |
| 5th string – Octave | 0 | Octave 2 |
| 4th string – Note | 2 | D |
| 4th string – Octave | 1 | Octave 3 |
| 3rd string – Note | 7 | G |
| 3rd string – Octave | 1 | Octave 3 |
| 2nd string – Note | 11 | B |
| 2nd string – Octave | 1 | Octave 3 |
| 1st string – Note | 4 | E |
| 1st string – Octave | 2 | Octave 4 |

Notice that the ID is followed by six note-and-octave pairs.

## 6. Detailed Explanation of the Requinto Preset

Now let's examine the custom requinto preset:

```text
Requinto    0    9    0    2    1    7    1    0    2    4    2    9    2
```

| Position | Value | Meaning |
|:---|:---:|:---|
| Name | Requinto | Preset name |
| ID | 0 | Custom preset identifier |
| 6th string – Note | 9 | A |
| 6th string – Octave | 0 | Octave 2 |
| 5th string – Note | 2 | D |
| 5th string – Octave | 1 | Octave 3 |
| 4th string – Note | 7 | G |
| 4th string – Octave | 1 | Octave 3 |
| 3rd string – Note | 0 | C |
| 3rd string – Octave | 2 | Octave 4 |
| 2nd string – Note | 4 | E |
| 2nd string – Octave | 2 | Octave 4 |
| 1st string – Note | 9 | A |
| 1st string – Octave | 2 | Octave 4 |

The result displayed by AP Guitar Tuner should be:

```text
A2 D3 G3 C4 E4 A4
```

## 7. Important Rules When Creating Custom Tunings

When adding new presets, keep the following rules in mind.

**Rule 1: Use the correct order of strings**

Always enter the strings from the lowest-pitched string to the highest-pitched string:

```text
6th string → 5th string → 4th string → 3rd string → 2nd string → 1st string
```

**Rule 2: Include all six strings**

For a six-string instrument, each preset must contain:

- 1 tuning name.
- 1 preset ID.
- 12 numerical values (six notes and six octave values).

**Rule 3: Use the correct note numbers**

Refer to the note conversion table in Section 3.1.

**Rule 4: Use the correct octave values**

Remember that AP Guitar Tuner uses internal octave values:

- 0 = Musical octave 2.
- 1 = Musical octave 3.
- 2 = Musical octave 4.

**Rule 5: Separate the values using TAB characters**

Use actual TAB characters between the fields, as in the existing presets.

Do not use spaces as field separators.

**Rule 6: Give each preset a descriptive name**

For example:

```text
Requinto
Ukulele
Banjo
Open D
Drop D
```

**Rule 7: Preserve the original presets**

Always make a backup of the original `preset.txt` before modifying it.

## 8. How to Create Tunings for Other Instruments

The same method can be used to create custom tunings for other stringed instruments, provided that the instrument's tuning falls within the pitch range supported by AP Guitar Tuner.

The general procedure is:

1. Find the correct tuning of the instrument.
2. Write down the notes from the lowest string to the highest string.
3. Determine the musical octave of each note.
4. Convert each note into its corresponding numerical value.
5. Convert each musical octave into the program's internal octave value.
6. Add the preset name and ID.
7. Place all values in the correct order.
8. Save the new line in `preset.txt`.
9. Restart AP Guitar Tuner and test the new tuning.

### Example: Creating a Custom Six-String Tuning

Suppose you want to create a new tuning with these notes:

```text
D A D G A D
```

First, determine the octave of each string.

Then convert each note into its numerical value using the note reference table.

Finally, write the preset using the same structure as the Standard E and Requinto examples.

**Important:** Do not assume that every instrument uses the same octave arrangement. Always check the actual pitch of each string.

## 9. Creating Presets Directly from AP Guitar Tuner

There is also an alternative way to create custom presets without manually calculating all the values.

1. Open AP Guitar Tuner.
2. Select an existing tuning.
3. Right-click on each string to change its tuning.
4. Set the six strings to the desired notes and octaves.
5. Click the **Add** button in the Presets section.
6. Enter the name of your new tuning, if requested.
7. Close the program and inspect the `preset.txt` file.

This method is particularly useful because it allows you to see exactly how AP Guitar Tuner stores a custom tuning.

You can then use the generated line as a reference for creating additional presets manually.

## 10. Compatibility and Limitations

- This preset file has been tested with the portable 64-bit (x64) version of AP Guitar Tuner.
- The 32-bit version has not been tested.
- The examples in this repository are designed for six-string tunings.
- The instrument must be within the pitch range supported by the tuner.
- Always verify the actual musical octave before creating a preset.

## 11. Contributing

If you discover additional useful tunings for guitars, requintos, ukuleles, or other stringed instruments, you can contribute by sharing the corresponding presets.

The goal of this repository is to make AP Guitar Tuner more useful for musicians who need alternative tunings and support for different instruments.

## 12. Credits and Downloads

**AP Guitar Tuner**

Original software by Audio Phonics.

Download: [Softpedia – AP Guitar Tuner](http://www.softpedia.com/get/Multimedia/Audio/Other-AUDIO-Tools/AP-Guitar-Tuner.shtml)

**Custom Presets Repository**

[https://github.com/wachin/AP-Guitar-Tuner-Preset](https://github.com/wachin/AP-Guitar-Tuner-Preset)

**License**

The custom preset file is shared for educational and practical use. The original AP Guitar Tuner software remains the property of its respective author.