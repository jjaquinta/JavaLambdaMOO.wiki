## <a name="match_word"></a>Function: list match_word (str word, str pattern)

This does a fuzzy match of _word_ against _pattern_. The _pattern_ may contain a `*`, which is interpreted as starting with everything ahead of that. If _pattern_ contains spaces, they are taken to be part of the pattern. The value returned is as follows:

`{ confidence, matchedWord, method, originalWord, matchedIPA, originalIPA }`

_confidence_ is a number value, from 0 to 1. The higher the value, the more confident the match. So a value of 0 means it does not match at all. A value of 1 means it is a perfect match. 

_matchedWord_ is the value to which the match relates. I.e. what it was calculated against.

_method_ indicates the algorithm used to produce the match. 0 = TEXT, 1 = IPA, 2 = CAVERPHONE, 3 = DOUBLE_METAPHONE.

_originalWord_ is what was passed in as _word_.

_matchedIPA_ is only returned if an IPA match was conducted. It is the rendering of the matched word in the International Phonetic Alphabet.

_originalIPA_ is only returned if an IPA match was conducted. It is the rendering of _word_ in the International Phonetic Alphabet.

## <a name="match_object"></a>Function: list match_object (str word, obj object)

This does a fuzzy match of _word_ against text renderings of _object_. It matches against the name property of the object. And also any elements in any `alias` property that is present. 

The result is a list of values as described in match_word for the highest confidence match of the elements considered for the object.

## <a name="match_list"></a>Function: list match_list (str word, list patterns, int limit)

This does a fuzzy match of _word_ against all the elements in _patterns_. It returns the highest confidence matches up to the given _limit_. If no _limit_ is given, 1 is assumed. The _patterns_ should contain strings formatted as indicated in match_word.

The result is a list of lists. The list elements are lists in the format given for match_word. There will be no more than _limit_ values returned, but there may be less if there are less original elements to match against, or there are not enough matches of sufficient merit.

## <a name="match_verb"></a>Function: list match_verb (str word, obj object)

This does a fuzzy match of _word_ against the verbs defined _object_ or any of its parents. Spaces in a verb's name are taken to denote aliases, and a `*` is a prefix match, as described above.

The result is a list of values as described in match_word for the highest confidence match of the elements considered for the object.

## <a name="match_verbs"></a>Function: list match_verbs (str word, list objects, int limit)

_objects_ is assumed to be a list of objects. This does a fuzzy match of _word_ against the verbs defined on each _object_ in the list, as defined for match_verb().

The result is a list of values as described in matchWord for the highest confidence match of the elements considered for the object.
