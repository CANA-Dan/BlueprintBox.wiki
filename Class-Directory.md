# Casts
This class contains some basic casts. I do plan to add a whole bunch in the future, but for now, this is all.
+ **String Array to Set** - allows you to cast an array of strings to a string set. useful for removing duplicates from an array
+ **Int Array to Set** - allows you to cast an array of ints to an int set. useful for removing duplicates from an array
+ **Int Set to Int Array** - allows you to cast an array of ints to an int set. can be used in conjunction with **Int Array to Set** to provide a cleaned array with no duplicates.
+ **Location to Transform** - allows you to create an array of Transforms with an array of vectors as input and a default rotation and scale.
+ **Location & Scale to Transform** - like the above function, but with the ability to set scale as well. any missing indices will be set to 0, and the longer of the two arrays will be used.
+ **Generate Vectors** - this generates an array of vectors for performance testing and debugging.
# Core
This class for multicast delegates and the core object reference. This allows the object to be used across all other classes for multi threading purposes.
+ **Create Blueprint Box Object** - used for a variety of multi threading operations. is used to prevent garbage collection and keep things from crashing on the async thread. its VERY important you set this to an object refence, and not just pull from the function, otherwise the garbage collector might come by and make everything stop working.
+ **Bind Done Calculating FFT** - allows you to get a return from the Calculate Spectrogram Async function.
# FFT Analysis
This class is audio analysis focused, not just fft analysis focused like the class name suggests. this class requires audio analysis tools in order to work, tho i do plan to make it not require it in the future.
+ **(Internal) Calculate FFT** - Marked as internal because its intended for the **(Internal) Make Spectrogram Color Array** function, but you can use it separately. it takes in an array of samples that are a multiple of 2, and returns an array of frequency information. this is a 1d function.
+ **(Internal) Make Spectrogram Color Array** - this is also marked as internal as its used for **Calculate Spectrogram Async**, but you can use it too. It returns a 2d array of uint8's, intended to be used in a texture. in unreal engine, its just a single long 1d array. To convert to a 2d array, the width is Spectrogram Samples, and the length is Spectrogram Bands (found in Spectrogram Input).
+ **(Internal) Make Spectrogram Color Array** - basically the same as the above function, but returns waveform instead of a spectrogram. textures are quite large for what they are, so dont set the width and height too large
+ **Calculate Spectrogram Async** - Allows you to generate a waveform or spectrogram asynchronously. returns a greyscale texture, 1 second in size. could work with mic inputs if you set it up correctly.
# MIDI
this was a project to see if i can make a midi importer from scratch, using no external libraries to copy from. the only references i used were documentation on the what each byte data uses. this is missing some stuff, like converting ticks to real time, but the raw importing and organization is all done in here. this also only works with strictly standard midi data. if the file doesn't import, try running it through audacity, with will probably clean up and fix the file.
+ **(Internal) Import Binary From Disk** - Used for importing MIDI, but can be used to import any binary file. returns an array of bytes.
+ **(Internal) Byte Array To Int** - Allows you to convert an array of bytes into its higher value int counterparts. If you want something like a 16 bit int, then give only 2 bytes.
+ **(Internal) Byte To Char** - Converts a byte into a char. Used to find MIDI Chunk headers, but usable for general binary files.
+ **(Internal) Is Valid Character** - this will check if anything is a valid, non special character. you can provide an optional array of additional characters to check for as well
+ **(Internal) Provide Midi Chunks** - Finds and provides midi header data.
+ **(Internal) Get Tick Delta** - finds the tick delta between the current midi note and the the previous. 
+ **(Internal) Get Midi Data Type** - will provide the note type at that specific index of the chunk
+ **(Internal) Get System Message** - will provide the system message at that specific index of the chunk
+ **(Internal) Get Meta Event** - will provide the meta event at that specific index of the chunk
+ **Import Midi** - returns an array of midi chunks, as well as notes, system, and meta events.
# Random Junk
This is a class containing a bunch of stuff that has no real home in the other classes. a mixed bag of useful functions. maybe. idk
+ **Get Object References** - Returns an array of all objects that are referencing that object. especially useful if garbage collecting isnt occurring for a specific object and you want to know why. this was previously on a Rama tutorial, but it was on the old forum/wiki and was almost lost to time.
+ **Set Custom Data Values** - Specifically for the Instanced Static Mesh Component. allows you to set a group of custom data values all at once.
+ **Swap Floats** - basically built for the Instanced Static Mesh Component but you can use it elsewhere. allows you to flipflop an array of arrays from 0 to 1 for example. or 10 to 20. or whatever two values you want.
+ **Destruct Object/Array** - Might work. Worked better in pre 5.0, but still works for some things. This function allows you to brute force mark something for destruction. May cause crashes if used incorrectly, espeically if the object in question is still on the render thread.
+ **Find Files/Directories** Was pulled from the BP File Utilities plugin, but with many upgrades. it allows you to set a max search depth instead of recursively looking forever, and its now async.
+ **Screen Space To World Space** - a specific and purpose built function that allows you check the distance from the camera to the a location along the X,Y plane with a specified height. it also has no issues with doing this calculation hundreds of miles off of origin, which line trace will have issues with (i know for sure pre 5.0. idk about post 5.0, but maybe).
+ **Get Instance Transforms** - returns an all instance transforms from an instance static mesh.
+ **Get Instance Transforms** - like above, but with the ability to specify which ones using an array.
+**Box Overlap Detection** - returns an array of all the overlapping ISM instances by index. Note that this expects the size of the mesh to be relative to 1 meter, and be a cube. This function was created because the original function that comes native with ISM's is broken and will detect over a larger overlap area than it should.
+ **Is Within Sphere** - similar to the FVector::Distance function, except it returns as a bool.
+ **Perlin Noise 1D/2D/3D** - this was based on the Simple noise generators plugin, but with better and smoother purlin noise, espeically at large scales
# Sorting
this is mainly just a bunch of radix sorts. maybe in the future ill add more sorting algorithms and make them auto detect what type should be used. idk if they are very optimized, but they should be decent. a few million items can be sorted in a reasonable amount of time, and they are close to linear in speed.
+ **Radix sort actors/ISM/Vectors** - All these functions are similar. they use a base 10 sorting system (in the future ill make them base 255, to better work with binary), so you have the ability to set accuracy, a higher accuracy takes longer to compute, with a lower accuracy taking less time. set depending on what you need.
+ **Compare String Arrays** - Compares two strings and spits out the differences and the parities.
+ **Get Actor/Transform/Vector axis** - Returns an axis in a programmatic way, using an enum