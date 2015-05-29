#### May 27-28, 2015
* added the following terms as "present" for Entomology:  
    * _Image Creator_ [MulCreator_tab] – (Specimen), present for all, text, mapped Backend FIMS Primary Field name [creator] matches the DwC Simple Multimedia extension field name, using [imageCreator] for clarity.  
    * _Image description_ [MulDescription] – (Specimen), present for all, text, mapped Backend FIMS Primary Field name [description] matches the DwC Simple Multimedia extension field name, using [imageDescription] for clarity.  
    * _Publish to Web?_ [AdmPublishWebNoPassword] - (Specimen), present for all, Y/N, mapped Backend FIMS Primary Field Name [imagePublish]  

* deleted "Plate Buffer" from list of available fields. Existing "Genetic Sample Preservation Medium" should be used instead.
* changed the following to "present" (shown in FIMS list but not pre-checked) for Entomology:  
    Genetic Sample Type Primary  
    Latitude Degrees  
    Latitude Minutes  
    Latitude Direction  
    Latitude Seconds  
    Longitude Degrees  
    Longitude Direction  
    Longitude Minutes  
    Longitude Seconds  
    Microhabitat Description  
* changed category for "DewarID" from ResearchWorkflow group to Tissue group