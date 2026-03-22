# Documentation of Attempted Methods
During the development of the project, we explored a number of different methods before reaching
the approach we currently use. This was necessary because some ideas looked suitable at first, but
became too slow, too limited, or not practical enough once we started implementing them. Since
entity extraction is one of the main parts of the system, most of the methods we explored were related
to extracting useful information from intelligence-style text.
### Manual and rule-based extraction
At the beginning, we considered using a manual or rule-based method to extract entities from
intelligence reports. This would involve creating specific rules, keywords, and regular expressions to
identify information such as names, dates, locations, organisations, and other important details from
the text. This seemed like a reasonable starting point because it was simple to understand and gave us
direct control over what was being extracted. It also looked useful for more structured patterns,
especially dates or other text formats that followed a predictable structure.
However, after looking into it more carefully, we realised that this approach would take too long to
develop properly. Intelligence reports are written in natural language, so the same type of information
can be written in many different ways. This meant that we would need to keep adding and adjusting
rules whenever new wording appeared. Because of this, the method would have been difficult to
maintain and not very efficient for the timescale of the project. For that reason, we decided that a fully
manual or rule-based method would not be practical as the main extraction approach.
### Using spaCy for entity extraction
After this, we moved on to using spaCy for entity extraction. spaCy is a natural language processing
library that can recognise named entities such as people, organisations, locations, and dates from
unstructured text. This was a better option than relying only on manual rules because it could handle
natural language in a more flexible way. Using spaCy allowed us to move towards a more automated
extraction process and reduced the amount of handcrafted logic that would otherwise be needed. It
was useful because it gave us a more realistic way of identifying common entity types from the
reports.
However, training and refining spaCy for our project took a lot of time. Since our text was more
specific than general everyday text, getting the model to perform in the way we wanted required
additional effort, testing, and adjustment. This slowed progress more than we expected. Because of
this, we decided to also introduce another method rather than relying only on spaCy.
### LLM-based extraction using the OpenAI ChatGPT API
Since spaCy was taking a significant amount of time to train and refine, we decided to also implement
an LLM-based extraction method using the OpenAI ChatGPT API. We had access to an OpenAI key,
which allowed us to use a large language model to extract entities from the text and also generate
intelligence reports. This approach gave us a more flexible way of handling unstructured intelligence
text. Instead of depending entirely on predefined rules or waiting for spaCy training to be fully
refined, the LLM-based method allowed us to continue development and process text in a more
adaptable way. It was especially useful because large language models can handle variation in
phrasing and context more naturally than a purely rule-based system. Another benefit was that this
method was not only used for extracting entities, but also for helping create intelligence reports from
the processed content. This made it more useful within the wider system, rather than being limited to
extraction only.
At the moment, both spaCy and the LLM-based OpenAI approach are being used to extract entities.
This has allowed us to compare methods and continue developing the system without depending on
only one solution. In practice, using both methods gave us more flexibility during development and
reduced the risk of relying entirely on a single extraction pipeline.
### OCR for handwritten or scanned documents
We also considered whether OCR could be used to process scanned or handwritten documents. This
was discussed because not all intelligence-related material is always available as plain typed text, so
being able to support scanned input could have made the system more flexible. The idea was that
OCR could convert scanned or image-based content into machine-readable text first, and then that text
could be passed through the normal extraction process. In theory, this would allow the system to
accept a wider range of inputs.
Although it was a useful idea, we did not include it in the final implementation. OCR, especially for
handwritten content, would have made the project much more complex and would also have
introduced accuracy issues. The quality of the results would depend on handwriting style, image
clarity, and formatting. Since our main focus was to make the core parts of the system work reliably,
OCR was considered more suitable as a future improvement.
### Simpler storage methods compared to database storage
We also had to decide how the extracted information should be stored. A simpler option would have
been to keep the data in temporary structures or in a basic format during processing. This would have
been easier to set up at the start and useful for quick testing. However, that would not have been
suitable for the full system. We needed the data to be editable, dynamic, and easy to update as new
reports were uploaded and new entities were extracted. We also needed to store reports properly, keep
track of extracted entities, and maintain the relationships between reports and entities. A simple
storage method would have made later updates and changes much harder to manage.
Because of this, we decided to use a database-driven approach with Django models. This took more
effort to design and set up, but it made the system much more flexible and better suited to the
changing data used in the project. It also meant that information could be updated more easily and
reused later for searching and visualisation.
### Graph creation tool
We initially chose to use d3 to create the graph, as this was recommended as a good starting point.
After implementing the graph using d3 we found that it worked well, though because we only did
integration late in the process, we did not have time to properly tune force variables to make the
graph appear as well as we otherwise may have been able to. This was caused by using a relatively
small amount of data when testing the graph’s appearance, resulting in the nodes appearing far too
close together when significantly more data is present. This was partially resolved by implementing
filtering, though that was more by happenstance as that was implemented prior to the issue being
found. That said, we did know that the graph could be cluttered even if we didn’t realise the extent of
the issue, which is why filtering was added – to aid users to find what they’re looking for and ignore
anything else.
### Conclusion
Overall, exploring these methods helped us understand what was realistic for the project. The manual
and rule-based approach was useful in the early stages, but it quickly became clear that it would take
too long to build and maintain properly. spaCy then gave us a more advanced NLP-based solution, but
training and refining it also required a significant amount of time. Because of this, we decided to also
implement an LLM-based extraction method using the OpenAI ChatGPT API. This allowed us to
continue development more efficiently, and at the moment both spaCy and the LLM-based approach
are extracting entities in the system. In addition, the OpenAI-based method is also being used to help
create intelligence reports. Other ideas, such as OCR, were considered as well, but were left outside
the final scope due to time and complexity. The graph was created using d3.