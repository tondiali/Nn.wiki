Welcome to the Nn wiki!
import kivy from kivy.app import App from kivy.uix.boxlayout import BoxLayout from kivy.uix.label import Label from kivy.uix.textinput import TextInput from kivy.uix.button import Button

class KasirApp(App): def build(self): self.total = 0

layout = BoxLayout(orientation='vertical', padding=10, spacing=10)
    
    self.input_name = TextInput(hint_text='Nama Barang', multiline=False)
    self.input_price = TextInput(hint_text='Harga', input_filter='int', multiline=False)
    self.input_qty = TextInput(hint_text='Jumlah', input_filter='int', multiline=False)
    
    self.result_label = Label(text='Total: Rp 0', font_size=20, bold=True)
    
    add_button = Button(text='Tambah Barang', size_hint=(1, 0.2), on_press=self.add_item)
    clear_button = Button(text='Hapus Semua', size_hint=(1, 0.2), on_press=self.clear_items)
    
    layout.add_widget(self.input_name)
    layout.add_widget(self.input_price)
    layout.add_widget(self.input_qty)
    layout.add_widget(add_button)
    layout.add_widget(clear_button)
    layout.add_widget(self.result_label)
    
    return layout

def add_item(self, instance):
    name = self.input_name.text.strip()
    price = self.input_price.text.strip()
    qty = self.input_qty.text.strip()
    
    if name and price.isdigit() and qty.isdigit():
        price = int(price)
        qty = int(qty)
        self.total += price * qty
        self.result_label.text = f'Total: Rp {self.total:,}'
        self.input_name.text = ''
        self.input_price.text = ''
        self.input_qty.text = ''

def clear_items(self, instance):
    self.total = 0
    self.result_label.text = 'Total: Rp 0'

if name == 'main': KasirApp().run()

