Fix markdown
This intended to be a quick guide on how  to make your own module. Its a work in process.

Make a new file in your favorite editor paste this in
    
    class Mynewmodule:
        def __init__(self):
            # xxx
            self.logger = logging.getLogger('modules.mynewmodule')
            htpc.MODULES.append({
                # Name is used for the settings list
                'name': 'Mynewmodule',
                # Adds a button next to save/cancel, if that one is pressed is calls function
                #
                 test': htpc.WEBDIR + "mynewmodule/test",
                # is used for 
                'id': 'mynewmodule',
                'fields': [
                    '''
                    type referes to html input type ex text, option, password
                    label: The "name" that you see to the left of input field
                    name: is the key that the db use to find stuff.
                    desc: Add a description field below that line. See that module settings for a example
                    #fbutton: Adds a button(link) next to the input example xxx
                    placeholder: Adds that text as a placeholder to the input field
                    '''
                    {'type':'bool', 'label':'Enable', 'name':'mynewmodule_enable'},
                    {'type':'text', 'label':'Host', 'name':'mynewmodule_host'},
                    {'type':'text', 'label':'Apikey', 'name':'mynewmodule_apikey'},
                    {'type': 'bool', 'label': 'Use SSL', 'name': 'mynewmodule_ssl'}
                ]})

In Htpc.py, find the function load_module, after the last lime of the function add:
    
    from modules.mynewmodule import Mynewmodule
    htpc.ROOT.mynewmodule = Mynewmodule()

Great you have made a settings page to your module! Lets check it out.

It should look something like this:
pic

Next step is to set the index. Cherrypys index is something special. Add this to your module. Remember the indents!

    # exposes the module to the handler. (So /mynewmodule return something)
    @cherrypy.expose()
    # Adds user control so this is protected
    @require()
    def index(self):
        return "HELLO! :)"


It should look like this:
pic
Thats isnt very pretty

Lets make it look like HTPC-Manager!
Open a new tab in your editor, paste the code below. Save it in /interfaces/default/html 

    <%inherit file="base.html"/>
    <% settings = self.attr.settings %>
    <div class="container">
        <div class="content maincontent">
            <h1 class="page-header page-title">
            <!-- The line below grabs the value of mynewmodule_host from the db and sets it as href
            -->
            <a href="http://${settings.get('mynewmodule_host')}" target="_blank">${settings.get('mynewmodule_name', 'Search')}</a>
            </h1>
        </div>
    </div>

In newmodule.py, we need to replace the last line in the index function with this:
   # Fetches the html page your created in /interfaces/default/html and the js file in /interface/default/js (more on that later)
   return htpc.LOOKUP.get_template('mynewmodule.html').render(scriptname='mynewmodule')
   

Does it look like this?
Pic
