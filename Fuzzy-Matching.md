Many match functions return a _map_ containing details of a match that has occurred. They all contain the same values, detailed here.

_confidence_ is a number value, from 0 to 1. The higher the value, the more confident the match. So a value of 0 means it does not match at all. A value of 1 means it is a perfect match. 

_matchedWord_ string. Is the value to which the match relates. I.e. what it was calculated against.

_method_ is a number. It indicates the algorithm used to produce the match. 0 = TEXT, 1 = IPA, 2 = CAVERPHONE, 3 = DOUBLE_METAPHONE.

_originalWord_ string. Is what was passed in to match with.

_matchedIPA_ string. Is only returned if an IPA match was conducted. It is the rendering of the matched word in the International Phonetic Alphabet.

_originalIPA_ string. Is only returned if an IPA match was conducted. It is the rendering of _word_ in the International Phonetic Alphabet.

_matchedCaverphone_ string. Is only returned if an CAVERPHONE match was conducted. It is the rendering of the matched word with the Caverphone algorithm.

_originalCaverphone_ string. Is only returned if an CAVERPHONE match was conducted. It is the rendering of the original word with the Caverphone algorithm

_matchedDoubleMetaphone_ string. Is only returned if an DOUBLE_METAPHONE match was conducted. It is the rendering of the matched word with the Double Metaphone algorithm.

_originalDoubleMetaphone_ string. Is only returned if an DOUBLE_METAPHONE match was conducted. It is the rendering of original word with the Double Metaphone algorithm.

_matchedObject_ object. If an object or verb match was done, this is the object that was matched.

_matchedVerb_ string. If a verb match was done, this is the name of the verb that was matched.

## <a name="match_word"></a>Function: map match_word (str word, str pattern)

This does a fuzzy match of _word_ against _pattern_. The _pattern_ may contain a `*`, which is interpreted as starting with everything ahead of that. If _pattern_ contains spaces, they are taken to be part of the pattern. 

The return value is a match map, as above.

## <a name="match_object"></a>Function: map match_object (str word, obj object)

This does a fuzzy match of _word_ against text renderings of _object_. It matches against any string returned by a title() verb if it exists. If not, the name property of the object. And also any elements in any `alias` property that is present. 

The return value is a match map, as above.

## <a name="match_list"></a>Function: list match_list (str word, list patterns, int limit)

This does a fuzzy match of _word_ against all the elements in _patterns_. It returns the highest confidence matches up to the given _limit_. If no _limit_ is given, 1 is assumed. The _patterns_ should contain strings, objects or lists.

The result is a list of match maps. There will be no more than _limit_ values returned, but there may be less if there are less original elements to match against, or there are not enough matches of sufficient merit.

## <a name="match_verb"></a>Function: map match_verb (str word, obj object)

This does a fuzzy match of _word_ against the verbs defined _object_ or any of its parents. Spaces in a verb's name are taken to denote aliases, and a `*` is a prefix match, as described above. Verbs with a profile of dobj=this, prep=none, iobj=this are ignored.

The result is a match map of the highest confidence match of the elements considered for the object.

## <a name="match_verbs"></a>Function: list match_verbs (str word, list objects, int limit)

_objects_ is assumed to be a list of objects. This does a fuzzy match of _word_ against the verbs defined on each _object_ in the list, as defined for match_verb().

The result is a list of match maps for the highest confidence match of the verbs considered for the object.
