The first step in creating a version of the scholia that contains all the parsed forms of the words was extracting the actual text of the scholia from the XML editions. We defined the text of the scholia as being only the comments, not the lemmata. The consistent structure of the HMT editions of scholia made this process easy. That is, the comment was always the second child of the root element (div). Then, we used a recursive function which returned only the text of each comment, with a little bit of remnant mark-up which we filtered out later.

Before feeding all of the words through Morpheus, we had to create a clean set of the unique words in the scholia. This was a somewhat lengthy process, as the result of the text-extract script were not perfect. There were many characters (punctuation marks especially) which would cause the parser to fail. In order to address this issue, we essentially brute-forced our way through the text, sending the list of words through the parser, recording every character which caused it to fail, adding it to a regular expression, and then re-running the parse until nothing failed. Once this was completed, we then had to extract the headword and identifier from each of these parses, which were in XML format. 

In order to create the parsed version of the text, each word had to be replaced with its parsed form. This proved to be the part of the process which took the most consideration. It was difficult to think of a way to keep the URN for each scholion, but have it paired to the parsed words rather than the surface forms. In addition, another challenge was the debate over what to do with orthographic variants which Morpheus did not recognize, and thus did not receive parses. We first tried throwing these all out, but decided that we would have a more complete text if we kept them in, just with an indication that it was "unknown." 

The end result is not necessarily the prettiest or most condensed script, but a collection of scripts which extracts the necessary text, parses all of the (parseable) words, and then aligns these parsed forms with the corresponding scholia URN.

The scripts used in this process are textExtract.sc (isolates the XML and get just the text out of the scholia), extractMorpheusPoS.sc (returns the surface form, lexical entity identifier, and part of speech in a three-column format), textParseBy10s.sc (feeds words into Morpheus in chunks of 10s for parsing), and assemblingParsedText-1 (creates final version of parsed text).
  



