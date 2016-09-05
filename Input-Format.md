ksl is repurposing this page so that it is a discussion of what to do about inputs in python.  I've put it on the wiki, because I would like everyone to be able to edit what's here until we reach some agreement on how to proceed

History:  The current input routines are in the routine rdpar.c.  They allow for inputs from the command line and for inputs from a command file.  This input has been part of Python since it was originally written (and has been used more generally by ksl for other c-programs he has written since the early 80s.  The idea for rdpar comes from a routine which was written by folks at CfA for use with the Einstein Observatory.

Statement of the problem:  (This is important.  We need to agree on what the problem, and ksl thinks it would be good if each of us stated the problem in his own way.)

ksl:  From my perspective, the main issue is that with domains we need to be doing an number of experiment with rearranging/adding and changing our input variables and we need an input system where we can do this which makes it as easy as possible to run older .pf files. For example, it would be helpful if when we add a variable, we do not need edit by hand all of the remainder of the inputs in a parameter file, but could still be read.  It would also be helpful if simply rearranging the variables could be done handled within Python itself.  We also need to be able handle optional/advanced variable more cleanly that we can at present.




rdpar - pros and cons

Pros
* One can enter all of the inputs interactively from the command line
* All of the information needed to run a model is stored in a file and hence it is easy to rerun models
* To add an input, one only needs to modify the appropriate section of python.  (One does not have to "register" the variable in a different database")
* We all understand how it works!

Cons
* Awkward to deal with inputs associated with hidden variables
* When inputs are rearranged, all of the input files have to be updated

What do other scientific packages of similar complexity do

TLUSTY/SYNSPEC - The routines read the primary input from a file that has to be constructed by the user.  The file is read from the command line as fort.5.  Various subsidiary (atomic data) are read in based on what is in the fort.t file.  There is a separate file which is used to change some of the internal defaults in the program that is written in a keyword=value type format and parsed.  In terms of python, this would be used for setting a lot of parameters that seldom change, like for example ionization_mode.

Cloudy - Cloudy is rather similar to TLUSY/SYNSPEC in a way.  It locks for an initialization file in the directory to set defaults, and then a usually shorter file is read from the command line.  

iraf/ciao - Both iraf and ciao effectively store input variables in a file that is set-up when the program is invoked the first time with pure defaults. There are routines in that operate on these files that can restore the defaults, or which allow the user to edit them.  Once you have the values that one wants, you can run the program either directly from the graphical routine, or from the command line.  Various parameters can be designated as sufficiently important, that in normal operation you are queried about them even if you initiate the routine from the command line.  This is something one can override. Generally, speaking the idea for all of these routines is that most of the input variables will be the same for a project, and that only a few will be changed each time the program is run.  

Possible improvements to rdpar

* Make it recursive (so that the order of variables is changed) and old parameter file would still work.  Presumably one would write a new parameter file with the variables in the changed order
* Make it recursive but mark a particular line as having been used when it is.  This might be helpful in situations where there are multiple domains of the same type
* Read advanced/optional commands from a separate file.  (One way to do this would be to pre-pend something, such as $ to the name field of an advanced command so that it would be rdint("$whatever",&i))


# Use cases

## Add a power law spectrum to a stellar model

### What would be required to make this change

Most of the photon generation is carried out with photon_gen.c.  For a star there are two separate routines, star_init and photon_gen_star.  (Essentially all radiation sources, the AGN, the Boundary Layer and the disk contain analogous routines).  The first routine determines how many photons to generate from the luminosity with an interval; the second actually generates the photons.  The choice of spectral type for photons to be generate is contained in the geo.star_spectype and geo.star_ion_spectype (one is for the choice during the ionization cycle and one is for the spectral cycle)  

Currently power law spectra are generated only for agn.  The actual generation of photons is done by a routine get_rand_pow which generates a single power law photon given the frequency range and the power law index (There are also analogous routines for broken power laws).  

To implement a power law model into a stellar wind model one would have to modify star_init and photon_gen_star to accept the extra options and then provide the variables that describe the power law (or broken power law).  This means adding an extra choice for geo.star_spectype and geo.star_ion_spectype and adding extra variables into geo.

### How the change would be implemented from an IO perspective

rdpar:  The change would be straightforward.  It just amounts to changing the comment part of the current rdpar statement of choices for stellar spectra, and instead of asking for the temperature, asking for the power law index.  

**JSON:** Conceptually, every object has a source associated with it. Python implements a series of fairly 'standard' types of source- BBs with a given T, power laws with a given set of coefficients. However, their implementation is very different for each type of model. So for .pf files, a star with a BB spectrum is: 

    System_type(0=star,1=binary,2=agn)   0
    [...]
    Star_radiation(y=1)	1
    [...]
    Rad_type_for_star(0=bb,1=models)_to_make_wind	0
    [...]
    rstar(cm)	1.32e12
    tstar	42000

The positioning is important but the rules governing it are unclear, and the relationship between the properties is not made obvious by the formatting either. If we wanted to add an X-Ray power law component to this, we'd need:

    System_type(0=star,1=binary,2=agn)   0
    [...]
    Star_radiation(y=1)	1
    [...]
    Rad_type_for_star(0=bb,1=models,2=bb+power_law)_to_make_wind	2
    [...]
    rstar(cm)	1.32e12
    tstar	42000
    star_power_law_index -0.5

These components are spread out across the file. Their names aren't internally consistent, and they aren't consistent with the same properties on other objects; knowing how to add an x-ray power law source to an AGN does not really help you add an x-ray power law source to a star. The internal workings of the code are very exposed to the user in the 'rad_type_for_star' line, as this is an internal property that doesn't really relate to the physical system. We do a lot of 'user telling the program what to expect later in the file' (e.g. the "Star_radiation" line) rather than making straightforward associations (e.g. if the user has specified a radiation type, then they want the star to emit radiation). It makes more sense to group the properties in a way that reflects the conceptual hierarchy of the system, and is consistent with how other objects might have their properties managed:

    "compact object" : {
        "type" : "star",
        "temperature" : 42000,
        "radius" : 1.32e12,
        "source" : {"type":"black body"}
    }

Alternate versions of the "source" and "radius" lines are:

    "source" : "black body"                               //Only works for BB where T is a property of the CO
    "source" : {"type":"black body", "temperature":42000} //Can remove T from star properties if not used other than in BB
    "source" : {"type":"black body", "temperature":42000, "units":"kelvin"} //Units can be optional
    "source" : {"black body":42000}                       //Can streamline, but no clear units
    "radius" : {"cm":1.32e12}
    "radius" : {"value":1.32e12,"units":"cm"}             //Can specify units.

With a more flexible input format, we could easily accept multiple of these; the {"type":"black body"} and flat "black body" could be aliases, default units could be cm. We could accept multiple types of units for radii, and convert as required internally (e.g. light days, schwartzchild radii) with minimal effort. Now, within this clear framework expanding to allow for a star with a black body and power law component would be simple:

    "compact object" : {
        "type" : "star",
        "temperature" : 42000,
        "radius" : 1.32e12,
        "source" : [
            {"type":"black body"},
            {"type":"power law", "index": -0.5}
        ]
    }

Under the hood, we see that a BB and PL are requested and use mode 2. If the user specifies a combination that results in a non-existent mode, we can throw an error and ask them to recreate the source block (either on the command line or in the file). However, it does make the structure clearer, and presents our code in a more physically sensible way- and hopefully, this would drive future additions to take place in a way that aligns better with the clear, hierarchical structure rather than as ad-hoc, specific single cases as many features are.

# Create a 2 component wind - say a fast inner wind and a slow outer wind, with full flexibility in terms of defining the wind parameters.

## What would be required to make this change

This is almost solely a matter currently of defining the domains.  No other changes to the program are required.  

### How the change would be implemented from an IO perspective

Currently the KWD and SV wind variables are read in from routines like get_sv_wind_params, which accept the domain number as a variable.  There is what functions as a steering routine called get_wind_params.  As a result, to get the variables in place, one simply has to define a new global model, e.g 2comp_wind and add logic within get_wind_params to "ask" what types of winds one wants and to called the underlying routines get_sv_wind_params or whatever.  If one wanted to generate two sv winds for two different zones, the rdpar file would end up with two sets of variables with the same names defining the wind.

**JSON:** If we would like to have multiple different domains, the current input format would require us to explicitly specify that we wanted to use domain style X, with Y domains. If these domains are of different types, the formatting would be important. There areb lots of properties labelled 'wind' that are global wind properties (e.g. ionisation mode), and wind-specific properties that would be set per domain that are not labelled as such (e.g. Coord.system).

    Wind_type(0=SV,10=2xSV,11=SV+failed)
    [...]
    Wind_ionization(0=on.the.spot,1=LTE,2=fixed,3=recalc_bb,5=recalc_pow,6=pairwise_bb,7=pairwise_pow)    9.0
    [...]
    Coord.system(0=spherical,1=cylindrical,2=spherical_polar,3=cyl_var)    1.0
    wind.radmax(cm)    1e+20
    Wind.dim.in.x_or_r.direction    100.0
    Wind.dim.in.z_or_theta.direction    200.0
    [...Rest of domain 1 wind...]
    sv.acceleration_length(cm)    1e+19
    sv.acceleration_exponent    0.6
    wind.filling_factor(1=smooth,<1=clumped)    0.01
    Coord.system(0=spherical,1=cylindrical,2=spherical_polar,3=cyl_var)    1.0
    wind.radmax(cm)    1e+20
    Wind.dim.in.x_or_r.direction    100.0
    Wind.dim.in.z_or_theta.direction    200.0
    [...Rest of domain 2 wind...]
    sv.acceleration_length(cm)    1e+19
    sv.acceleration_exponent    0.6
    wind.filling_factor(1=smooth,<1=clumped)    0.01

The outcome of this is to make the definition of multiple winds muddy, and to make adapting a single-wind model to multiple winds difficult as which entries correspond to a single wind and which to winds in general are not clear. In a json implementation, the user would simply specify what sort of winds they want. Under the hood, the code could then decide which of the Wind_type modes to use, throwing an error if the configuration the user requests is not supported. The domain functionality should, however, mean that this is not a concern. So, for example, a 2-component SV wind would be implemented as:

    "simulation_parameters":
    {
        "ionisation_mode":"Macro-atom",
        "atomic_data":"FILENAME",
    },
    "compact_object":
    {
        "class":"AGN",
        "radius": 8.85667e14,
        "disk":
        {
            "radius":1e17,					
            "wind":[
            {
                "type":"SV",
                "outflow_rate":2,
                "filling_factor":0.1,
                "temperature":10000,
                "geometry":
                {
                    "coordinates":"cylindrical",
                    "dimensions":[100,200]
                },
                "launching_radius":
                [
                    {"CO_radii":50}, {"CO_radii":75}
                ],
                "launching_angles":[70,82],
                "maximum_radius":1e20,
                "source":"plasma",
                "acceleration_length":1e19,
                "acceleration_exponent":0.5,
                "v_infinity":1.0
            },
            {
                "type":"SV",
                "outflow_rate":3,
                "filling_factor":0.1,
                "temperature":10000,
                "geometry":
                {
                    "coordinates":"cylindrical",
                    "dimensions":[100,200]
                },
                "launching_radius":
                [
                    {"CO_radii":75}, {"CO_radii":100}
                ],
                "launching_angles":[70,82],
                "maximum_radius":1e20,
                "source":"plasma",
                "acceleration_length":1e20,
                "acceleration_exponent":0.6,
                "v_infinity":1.0
            }]
        }
    }

This setup makes it easy to see where a wind begins and ends, and makes copy-pasting winds between models easy. Determining how many domains are needed can be done in a preprocessing stage, and then each wind object can simply be parsed and processed independently. It also makes it easy to expand winds; should we want them to have different ionisation modes (e.g. to neglect macro-atoms in those areas where matom processes are unimportant, or change the wind composition in different regions).

# JSON Proposals
The design spec for the JSON input files is documented on the [[JSON-Input-Specification]] page.

## Multiple Units
JSON files are structured as a series of objects with keys and values. When you query a file for a given key, it returns the property for that key. This can be a simple value (string, int, float or bool) *or* it can be another object. This gives the input format a great deal of flexibility; if you expect a key to correspond to a distance, you would expect it to be a float.

Our current code can only support reading in a float for a given key. With JSON, we can read a key and validate the returned value; if it's a float, we can assume it uses cgs units. If it's *not* a float, it can be an object, and within this object, we can have another key:value pair. This can detail the units of the value, and we can convert it into cgs.

In the proposed new scheme, inputs like `"radius":1e19` and `"radius": {"cm":1e19}` would both be valid and both set the same value. The system would also support inputs like `"radius":{"ly":0.3}` or `"radius":{"CO_radii":10}` (for compact object radii)- making it more flexible, but also more explicit about what each variable actually is. 

This would be implemented code-wise by simply having a function like `read_distance(object,key,&value,default,minimum)`. The key would be found in the file and converted into cgs from any of the possible formats specified in the values section of the JSON spec. If the value is below the minimum, it would be rejected and the user would be required to enter it. If the value is not found, the user would be required to enter it and the default would be shown (like the current implementation of rdpar); alternatively, the program would simply silently assume the default (for `read_distance_optional()`, say). We could add the ability to display a custom description string when requesting input from the user too.

(This is where one of the unfortunate limitations of c vs c++/Fortran/modern languages comes in; it would be nice to be able to overload a function like read_distance with optional/non-optional/minimum/no-minimum versions that were automatically selected based on the input).

It would be possible to keep the actual developer experience of handling input more-or-less the same. The user experience in interactive mode would be functionally very similar too.

## Advantages of JSON: Ease of expanding existing models
Expanding an existing model in the JSON structure is simple, as the only position-sensitivity is hierarchical. If a new key needs adding to an old file, it can simply be dropped into the appropriate location in the hierarchy. As long as each key-value pair is correctly separated by commas, the file will remain valid. 

Keys can still be added via the command line as with the existing rdpar method.