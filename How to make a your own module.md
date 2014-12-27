## How to make your own module.
Fix markdown
This intended to be a quick guide on how  to make your own module. Its a work in process.

Make a new file in your favorite editor paste this in
    
    class Mynewmodule:
        def __init__(self):
            # xxx
            self.logger = logging.getLogger('modules.mynewmodule')
            htpc.MODULES.append({
                # Name is used for the settings list
                'name': 'Newznab',
                # Adds a button next to save/cancel, if that one is pressed is calls function
                #
                 test': htpc.WEBDIR + "couchpotato/getapikey",
                # is used for 
                'id': 'nzbsearch',
                'fields': [
                    '''
                    type referes to html input type ex text, option, password
                    label: The "name" that you see to the left of input field
                    name: is the key that the db use to find stuff.
                    desc: Add a description field below that line. See that module settings for a example
                    #fbutton: Adds a button(link) next to the input example xxx
                    placeholder: Adds that text as a placeholder to the input field
                    '''
                    {'type':'bool', 'label':'Enable', 'name':'nzbsearch_enable'},
                    {'type':'text', 'label':'Host', 'name':'newznab_host'},
                    {'type':'text', 'label':'Apikey', 'name':'newznab_apikey'},
                    {'type': 'bool', 'label': 'Use SSL', 'name': 'newznab_ssl'}
                ]})
    
Great you have made a settings page to your module! Lets check it out.

It should look something like this:
pic

Next step is to set the index. Cherrypys index is something special. Add this to your module.

    # exposes the module to the handler. (So /mynewmodule return something)
    @cherrypy.expose()
    # Adds user control so this is protected
    @require()
    def index(self):
        # Fetches the html page your created in /interfaces/default/html and the js file in              interfaces/default/js 
        return htpc.LOOKUP.get_template('sickbeard.html').render(scriptname='sickbeard') 


In the modules folder, save your file (mynewmodule.py)

In Htpc.py, find the function load_module, after the last lime of the function add:
      ```    from modules.mynewmodule import Mynewmodule
      htpc.ROOT.mynewmodule = Mynewmodule()```

