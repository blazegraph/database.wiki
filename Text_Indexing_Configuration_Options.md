[ConfigurableAnalyzerFactory](https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.html)
class can be used with the blazegraph properties file to specify which
[Analyzers](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/Analyzer.html?is-external=true)
are used for which languages. Languages are specified by the language
tag on RDF literals, which conform with
[RFC 5646](http://www.rfc-editor.org/rfc/rfc5646.txt). Within blazegraph
plain literals are assigned to the default locale's language.
The blazegraph properties are used to map language ranges, as specified
by [RFC 4647](http://www.rfc-editor.org/rfc/rfc4647.txt) to classes
which extend
[Analyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/Analyzer.html?is-external=true).
Supported classes included all the natural language specific classes
from [Lucene](https://lucene.apache.org/), and also:

  - [PatternAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/miscellaneous/PatternAnalyzer.html?is-external=true)
  - [TermCompletionAnalyzer](https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html)
  - [KeywordAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/KeywordAnalyzer.html?is-external=true)
  - [SimpleAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/SimpleAnalyzer.html?is-external=true)
  - [StopAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/StopAnalyzer.html?is-external=true)
  - [WhitespaceAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/WhitespaceAnalyzer.html?is-external=true)
  - [StandardAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/standard/StandardAnalyzer.html?is-external=true)

More generally any subclass of
[Analyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/Analyzer.html?is-external=true)
that has at least one constructor matching:

  - no arguments
  - [Version](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/util/Version.html?is-external=true)
  - [Version](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/util/Version.html?is-external=true),
    [Set](http://docs.oracle.com/javase/7/docs/api/java/util/Set.html?is-external=true)

is usable. If the class has a static method named `getDefaultStopSet()`
then this is assumed to do what it says on the can; some of the Lucene
analyzers store their default stop words elsewhere, and such stopwords
are usable by this class. If no stop word set can be found, and there is
a constructor without stopwords and a constructor with stopwords, then
the former is assumed to use a default stop word set. Configuration is
by means of the blazegraph properties file. All relevant properties
start `com.bigdata.search.ConfigurableAnalyzerFactory` which we
abbreviate to `c.b.s.C` in this documentation. Properties from
[Options](https://www.blazegraph.com/docs/api/index.html) apply to the
factory. Other properties, from
[AnalyzerOptions](https://www.blazegraph.com/docs/api/index.html) start
with `c.b.s.C.analyzer.`<em>`language-range`</em> where
<em>`language-range`</em> conforms with the extended language range
construct from [RFC 4647
section 2.2](https://tools.ietf.org/html/rfc4647#section-2.2). There is
an issue that bigdata does not allow '\*' in property names, and we use
the character '_' to substitute for '\*' in extended language ranges in
property names. These are used to specify an analyzer for the given
language range. If no analyzer is specified for the language range `*`
then the
[StandardAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/standard/StandardAnalyzer.html)
is used. Given any specific language, then the analyzer matching the
longest configured language range, measured in number of subtags is
returned by {@link \#getAnalyzer(String, boolean)} In the event of a
tie, the alphabetically first language range is used. The algorithm to
find a match is "Extended Filtering" as defined in [section 3.3.2 of
RFC 4647](https://tools.ietf.org/html/rfc4647#section-3.3.2). Some
useful analyzers are as follows:

|                                                                                                                              |                                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [KeywordAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/KeywordAnalyzer.html)               | This treats every lexical value as a single search token                                                                  |
| [WhitespaceAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/WhitespaceAnalyzer.html)         | This uses whitespace to tokenize                                                                                          |
| [PatternAnalyzer](http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/miscellaneous/PatternAnalyzer.html) | This uses a regular expression to tokenize                                                                                |
| [TermCompletionAnalyzer](https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html)                 | This uses up to three regular expressions to specify multiple tokens for each word, to address term completion use cases. |
| [EmptyAnalyzer](https://www.blazegraph.com/docs/api/com/bigdata/search/EmptyAnalyzer.html)                                   | This suppresses the functionality, by treating every expression as a stop word.                                           |

There are in addition the language specific analyzers that are included
by using the option
[Options\#NATURAL_LANGUAGE_SUPPORT](https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.Options.html#NATURAL_LANGUAGE_SUPPORT).
By setting this option to `true`, then all the known Lucene Analyzers
for natural languages are used for a range of language tags. These
settings may then be overridden by the settings of the user.
Specifically the following properties are loaded, prior to loading the
user's specification (with c.b.s.C expanding to
com.bigdata.search.ConfigurableAnalyzerFactory)

    c.b.s.C.analyzer._.like=eng
    c.b.s.C.analyzer.por.analyzerClass=org.apache.lucene.analysis.br.BrazilianAnalyzer
    c.b.s.C.analyzer.pt.like=por
    c.b.s.C.analyzer.zho.analyzerClass=org.apache.lucene.analysis.cn.ChineseAnalyzer
    c.b.s.C.analyzer.chi.like=zho
    c.b.s.C.analyzer.zh.like=zho
    c.b.s.C.analyzer.jpn.analyzerClass=org.apache.lucene.analysis.cjk.CJKAnalyzer
    c.b.s.C.analyzer.ja.like=jpn
    c.b.s.C.analyzer.kor.like=jpn
    c.b.s.C.analyzer.ko.like=kor
    c.b.s.C.analyzer.ces.analyzerClass=org.apache.lucene.analysis.cz.CzechAnalyzer
    c.b.s.C.analyzer.cze.like=ces
    c.b.s.C.analyzer.cs.like=ces
    c.b.s.C.analyzer.dut.analyzerClass=org.apache.lucene.analysis.nl.DutchAnalyzer
    c.b.s.C.analyzer.nld.like=dut
    c.b.s.C.analyzer.nl.like=dut
    c.b.s.C.analyzer.deu.analyzerClass=org.apache.lucene.analysis.de.GermanAnalyzer
    c.b.s.C.analyzer.ger.like=deu
    c.b.s.C.analyzer.de.like=deu
    c.b.s.C.analyzer.gre.analyzerClass=org.apache.lucene.analysis.el.GreekAnalyzer
    c.b.s.C.analyzer.ell.like=gre
    c.b.s.C.analyzer.el.like=gre
    c.b.s.C.analyzer.rus.analyzerClass=org.apache.lucene.analysis.ru.RussianAnalyzer
    c.b.s.C.analyzer.ru.like=rus
    c.b.s.C.analyzer.tha.analyzerClass=org.apache.lucene.analysis.th.ThaiAnalyzer
    c.b.s.C.analyzer.th.like=tha
    c.b.s.C.analyzer.eng.analyzerClass=org.apache.lucene.analysis.standard.StandardAnalyzer
    c.b.s.C.analyzer.en.like=eng

## List of Options

<table>
<tbody>
<tr class="odd">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#ANALYZER_CLASS">analyzerClass</a></p></td>
<td><p>If specified this is the fully qualified name of a subclass of <a href="http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/Analyzer.html?is-external=true">Analyzer</a> that has appropriate constructors. This is set implicitly if some of the options below are selected (for example <a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#PATTERN">PATTERN</a>). For each configured language range, if it is not set, either explicitly or implicitly, then <a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#LIKE">LIKE</a> must be specified.</p></td>
</tr>
<tr class="even">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#LIKE">like</a></p></td>
<td><p>The value of this property is a language range, for which an analyzer is defined. Treat this language range in the same way as the specified language range. Loops are not permitted. If this option is specified for a language range, then no other option is permitted.</p></td>
</tr>
<tr class="odd">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#STOPWORDS">stopwords</a></p></td>
<td><p>The value of this property is one of:</p>
<ul>
<li><code>none</code> - This analyzer is used without stop words.</li>
<li><code>default</code> - Use the default setting for stopwords for this analyzer. It is an error to set this value on some analyzers such as <a href="http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/SimpleAnalyzer.html?is-external=true">SimpleAnalyzer</a> that do not support stop words. A fully qualified class name ... of a subclass of <a href="http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/Analyzer.html?is-external=true">Analyzer</a> which has a static method <code>getDefaultStopSet()</code>, in which case, the returned set of stop words is used. If the <a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#ANALYZER_CLASS">analyzerClass</a> does not support stop words then any value other than <a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#STOPWORDS_VALUE_NONE">STOPWORDS_VALUE_NONE</a> is an error. If the <a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#ANALYZER_CLASS">analyzerClass</a> does support stop words then the default value is <a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#STOPWORDS_VALUE_DEFAULT">STOPWORDS_VALUE_DEFAULT</a></li>
</ul></td>
</tr>
<tr class="even">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#PATTERN">pattern</a></p></td>
<td><p>The value of the pattern parameter to [<a href="http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/miscellaneous/PatternAnalyzer.html?is-external=true#PatternAnalyzer(org.apache.lucene.util.Version,%20java.util.regex.Pattern,%20boolean,%20java.util.Set">http://lucene.apache.org/core/3_0_3/api/all/org/apache/lucene/analysis/miscellaneous/PatternAnalyzer.html?is-external=true#PatternAnalyzer(org.apache.lucene.util.Version,%20java.util.regex.Pattern,%20boolean,%20java.util.Set</a>) PatternAnalyzer(Version, Pattern, boolean, Set)] (Note the <a href="http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html?is-external=true#UNICODE_CHARACTER_CLASS">Pattern#UNICODE_CHARACTER_CLASS</a> flag is enabled). It is an error if a different analyzer class is specified.</p></td>
</tr>
<tr class="odd">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#WORD_BOUNDARY">wordBoundary</a></p></td>
<td><p>The value of the wordBoundary parameter to [<a href="https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean">https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean</a>) TermCompletionAnalyzer#TermCompletionAnalyzer(Pattern, Pattern, Pattern, boolean)] (Note the <a href="http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html?is-external=true#UNICODE_CHARACTER_CLASS">Pattern#UNICODE_CHARACTER_CLASS</a> flag is enabled). It is an error if a different analyzer class is specified.</p></td>
</tr>
<tr class="even">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#SUB_WORD_BOUNDARY">subWordBoundary</a></p></td>
<td><p>The value of the subWordBoundary parameter to [<a href="https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean">https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean</a>) TermCompletionAnalyzer#TermCompletionAnalyzer(Pattern, Pattern, Pattern, boolean)] (Note the <a href="http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html?is-external=true#UNICODE_CHARACTER_CLASS">Pattern#UNICODE_CHARACTER_CLASS</a> flag is enabled). It is an error if a different analyzer class is specified. The default sub-word boundary is a pattern that never matches, i.e. there are no sub-word boundaries. <code>Pattern.compile("(?!)")</code></p></td>
</tr>
<tr class="odd">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#SOFT_HYPHENS">softHyphens</a></p></td>
<td><p>The value of the softHyphens parameter to [<a href="https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean">https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean</a>) TermCompletionAnalyzer#TermCompletionAnalyzer(Pattern, Pattern, Pattern, boolean)] (Note the <a href="http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html?is-external=true#UNICODE_CHARACTER_CLASS">Pattern#UNICODE_CHARACTER_CLASS</a> flag is enabled). It is an error if a different analyzer class is specified.</p></td>
</tr>
<tr class="even">
<td><p><a href="https://www.blazegraph.com/docs/api/com/bigdata/search/ConfigurableAnalyzerFactory.AnalyzerOptions.html#ALWAYS_REMOVE_SOFT_HYPHENS">alwaysRemoveSoftHyphens</a></p></td>
<td><p>The value of the alwaysRemoveSoftHypens parameter to [<a href="https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean">https://www.blazegraph.com/docs/api/com/bigdata/search/TermCompletionAnalyzer.html#TermCompletionAnalyzer(java.util.regex.Pattern,%20java.util.regex.Pattern,%20java.util.regex.Pattern,%20boolean</a>) TermCompletionAnalyzer#TermCompletionAnalyzer(Pattern, Pattern, Pattern, boolean)] (Note the <a href="http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html?is-external=true#UNICODE_CHARACTER_CLASS">Pattern#UNICODE_CHARACTER_CLASS</a> flag is enabled). It is an error if a different analyzer class is specified. Default value is <code>false</code></p></td>
</tr>
</tbody>
</table>

## Disable Stopwords

Use the following parameters in the blazegraph properties file to
completely disable stopwords:

    com.bigdata.search.FullTextIndex.analyzerFactoryClass=com.bigdata.search.ConfigurableAnalyzerFactory
    com.bigdata.search.ConfigurableAnalyzerFactory.analyzer.eng.analyzerClass=org.apache.lucene.analysis.standard.StandardAnalyzer
    com.bigdata.search.ConfigurableAnalyzerFactory.analyzer.eng.stopwords=none
    com.bigdata.search.ConfigurableAnalyzerFactory.analyzer._.like=eng