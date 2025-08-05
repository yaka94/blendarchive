bl_info = {
    "name": "Blender Asset Packer (Inline)",
    "category": "System",
    "version": (2, 9),  # Updated version number
    "blender": (4, 2, 0),
    "description": "Packs all linked assets and textures into a single archive folder and ZIP file.",
    "location": "File > Export"
}

import bpy
import os
import shutil
import zipfile
import tempfile
import json
import subprocess
from pathlib import Path
from collections import deque

# --- Timer for UI message ---
class PACKER_OT_show_message_timer(bpy.types.Operator):
    bl_idname = "packer.show_message_timer"
    bl_label = "Show Archive Message"
    _timer = None
    
    # Store message details as properties
    message: bpy.props.StringProperty()
    title: bpy.props.StringProperty()
    icon: bpy.props.StringProperty()

    def modal(self, context, event):
        if event.type == 'TIMER':
            if self.message:
                self.show_message_box(self.message, self.title, self.icon)
            
            self.cancel(context)
            return {'FINISHED'}
        return {'RUNNING_MODAL'}

    def execute(self, context):
        context.window_manager.modal_handler_add(self)
        self._timer = context.window_manager.event_timer_add(0.1, window=context.window)
        return {'RUNNING_MODAL'}

    def cancel(self, context):
        if self._timer:
            context.window_manager.event_timer_remove(self._timer)
            self._timer = None

    def show_message_box(self, message="", title="Archivage", icon='INFO'):
        def draw(self, context):
            lines = message.split('\n')
            for line in lines:
                if line.strip():
                    self.layout.label(text=line)
        bpy.context.window_manager.popup_menu(draw, title=title, icon=icon)

# --- Main Packer Logic Class ---
class AssetPacker:
    def __init__(self, operator_context):
        self.context = operator_context
        self.progress_total = 0
        self.progress_current = 0
        self.status_message = ""
        self.archive_folder_name = "archive"
        self.supported_image_formats = {'.png', '.jpg', '.jpeg', '.tiff', '.tif', '.bmp', '.tga', '.exr', '.hdr'}
        self.preserve_relative_structure = True
        self.force_load_all_assets = True

    def update_progress(self, current, total, message):
        self.progress_current = current
        self.progress_total = total
        self.status_message = message
        if total > 0:
            percent = int((current / total) * 100)
            print(f"[{percent:3d}%] {message}")
        else:
            print(f"[---] {message}")

    def normalize_relative_path(self, src_path, base_dir, archive_dir, fallback_subdir="textures"):
        try:
            rel_path = src_path.relative_to(base_dir)
            if '..' in rel_path.parts:
                print(f"⚠️  Path goes up, redirecting: {src_path.name} -> {fallback_subdir}/")
                return archive_dir / fallback_subdir / src_path.name
            return archive_dir / rel_path
        except ValueError:
            print(f"⚠️  External file, redirecting: {src_path.name} -> {fallback_subdir}/")
            return archive_dir / fallback_subdir / src_path.name

    def create_archive_folder(self):
        self.update_progress(0, 100, "🏗️  Creating archive folder...")
        blend_path = bpy.data.filepath
        if not blend_path:
            raise RuntimeError("❌ Please save your .blend file before archiving.")
        
        blend_dir = Path(blend_path).parent
        archive_dir = blend_dir / self.archive_folder_name
        
        if archive_dir.exists():
            self.update_progress(5, 100, "🗑️  Cleaning up existing archive...")
            shutil.rmtree(archive_dir)
        
        archive_dir.mkdir(exist_ok=True)
        self.update_progress(10, 100, f"📁 Archive folder created: {archive_dir.name}")
        return archive_dir, Path(blend_path)

    def extract_and_copy_assets(self, blend_path, archive_dir, collected_assets):
        """Extracts and copies assets from a blend file using a subprocess."""
        blend_path = Path(blend_path)
        print(f"🔍 Extracting assets from: {blend_path.name}")
        
        with tempfile.TemporaryDirectory() as tmpdir:
            script_path = Path(tmpdir) / "extract_assets.py"
            output_json = Path(tmpdir) / "extraction.json"
            
            extraction_script = f'''
import bpy
import json
import os
from pathlib import Path

result = {{"images": [], "linked_blends": [], "blend_dir": str(Path(bpy.data.filepath).parent)}}

image_paths = set()
for img in bpy.data.images:
    if img.source == 'FILE' and img.filepath:
        abs_path = bpy.path.abspath(img.filepath)
        if os.path.exists(abs_path):
            image_paths.add(abs_path)

for mat in bpy.data.materials:
    if mat.use_nodes and mat.node_tree:
        for node in mat.node_tree.nodes:
            if node.type == 'TEX_IMAGE' and hasattr(node, 'image') and node.image and node.image.filepath:
                abs_path = bpy.path.abspath(node.image.filepath)
                if os.path.exists(abs_path):
                    image_paths.add(abs_path)

for abs_path in image_paths:
    result["images"].append({{"abs_path": abs_path}})

for lib in bpy.data.libraries:
    lib_path = bpy.path.abspath(lib.filepath)
    if os.path.exists(lib_path) and lib_path.lower().endswith('.blend'):
        result["linked_blends"].append({{"abs_path": lib_path}})

with open(r'{output_json}', 'w', encoding='utf-8') as f:
    json.dump(result, f, indent=2)
'''
            script_path.write_text(extraction_script, encoding='utf-8')
            
            try:
                cmd = [
                    bpy.app.binary_path,
                    "--background",
                    str(blend_path),
                    "--python", str(script_path),
                ]
                
                subprocess.run(cmd, capture_output=True, text=True, timeout=120, check=True)
                
                if output_json.exists():
                    with open(output_json, 'r', encoding='utf-8') as f:
                        data = json.load(f)
                    
                    blend_source_dir = Path(data.get("blend_dir", blend_path.parent))
                    
                    for img_info in data.get("images", []):
                        src_path = Path(img_info["abs_path"])
                        if str(src_path) not in collected_assets:
                            if src_path.exists() and src_path.suffix.lower() in self.supported_image_formats:
                                dst_path = self.normalize_relative_path(src_path, blend_source_dir, archive_dir, "textures")
                                dst_path.parent.mkdir(parents=True, exist_ok=True)
                                
                                counter = 1
                                stem = dst_path.stem
                                suffix = dst_path.suffix
                                while dst_path.exists():
                                    dst_path = dst_path.parent / f"{stem}_{counter:02d}{suffix}"
                                    counter += 1
                                
                                shutil.copy2(src_path, dst_path)
                                collected_assets[str(src_path)] = dst_path
                                print(f"🖼️  Copied image: {src_path.name}")
                            else:
                                print(f"❌ Image not found or unsupported: {src_path}")
                    
                    for lib_info in data.get("linked_blends", []):
                        src_path = Path(lib_info["abs_path"])
                        if str(src_path) not in collected_assets:
                            if src_path.exists():
                                dst_path = self.normalize_relative_path(src_path, blend_source_dir, archive_dir, "libraries")
                                dst_path.parent.mkdir(parents=True, exist_ok=True)
                                shutil.copy2(src_path, dst_path)
                                collected_assets[str(src_path)] = dst_path
                                print(f"📦 Library copied: {src_path.name}")
                            else:
                                print(f"❌ Library not found: {src_path}")

            except subprocess.CalledProcessError as e:
                print(f"⚠️  Subprocess error for {blend_path.name}: {e.stderr}")
            except subprocess.TimeoutExpired:
                print(f"⏰ Timeout during extraction from {blend_path.name}")
            except Exception as e:
                print(f"❌ Error during extraction from {blend_path.name}: {e}")

    def update_paths_in_copy(self, archived_blend_path, asset_mapping, original_blend_path):
        self.update_progress(90, 100, "🔄 Updating paths in the archive...")
        
        bpy.ops.wm.open_mainfile(filepath=str(archived_blend_path), load_ui=False)
        
        archive_dir = archived_blend_path.parent
        
        # Update library paths
        for lib in bpy.data.libraries:
            abs_path = str(Path(bpy.path.abspath(lib.filepath, library=lib)))
            if abs_path in asset_mapping:
                dst_path = asset_mapping[abs_path]
                new_rel_path = bpy.path.relpath(str(dst_path), start=str(archive_dir))
                lib.filepath = f'//{new_rel_path}'
                print(f"🔗 Relinked library: {Path(abs_path).name} -> {lib.filepath}")
            else:
                # If a library was not collected, it might be an issue.
                print(f"⚠️  Skipped relinking library: {Path(abs_path).name} (not found in mapping)")
                
        # Update image paths
        for img in bpy.data.images:
            if img.source == 'FILE' and img.filepath:
                abs_path = str(Path(bpy.path.abspath(img.filepath)))
                if abs_path in asset_mapping:
                    dst_path = asset_mapping[abs_path]
                    new_rel_path = bpy.path.relpath(str(dst_path), start=str(archive_dir))
                    img.filepath = f'//{new_rel_path}'
                    print(f"🖼️  Relinked image: {Path(abs_path).name} -> {img.filepath}")
                else:
                    print(f"⚠️  Skipped relinking image: {Path(abs_path).name} (not found in mapping)")
        
        bpy.ops.wm.save_mainfile(filepath=str(archived_blend_path))
        print("✅ Path update completed.")
        
        bpy.ops.wm.open_mainfile(filepath=str(original_blend_path), load_ui=False)
        
        return archived_blend_path

    def create_zip(self, archive_dir):
        zip_path = Path(str(archive_dir) + ".zip")
        self.update_progress(95, 100, f"📦 Creating ZIP archive: {zip_path.name}")
        
        try:
            with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED, compresslevel=6) as zipf:
                for file_path in archive_dir.rglob('*'):
                    if file_path.is_file():
                        arc_name = file_path.relative_to(archive_dir)
                        zipf.write(file_path, arc_name)
        except Exception as e:
            raise RuntimeError(f"Failed to create ZIP archive: {e}")
        
        size_mb = zip_path.stat().st_size / (1024 * 1024)
        print(f"✅ ZIP archive created: {zip_path} ({size_mb:.2f} MB)")
        return zip_path

    def run(self):
        try:
            self.update_progress(0, 100, "🚀 Starting archive process...")
            
            archive_dir, original_blend_path = self.create_archive_folder()
            
            self.update_progress(15, 100, "📦 Collecting all assets recursively...")
            
            collected_assets = {}
            blends_to_process = deque([original_blend_path])

            while blends_to_process:
                current_blend = blends_to_process.popleft()
                
                # Use a single dictionary to collect all assets (images and libraries)
                self.extract_and_copy_assets(current_blend, archive_dir, collected_assets)

                # Now, find new libraries to process
                for abs_path, dst_path in collected_assets.items():
                    if dst_path.suffix.lower() == '.blend' and dst_path not in blends_to_process:
                        blends_to_process.append(dst_path)

            img_count = sum(1 for p in collected_assets.values() if p.suffix.lower() in self.supported_image_formats)
            lib_count = sum(1 for p in collected_assets.values() if p.suffix.lower() == '.blend')
            self.update_progress(80, 100, f"✅ Collection complète : {lib_count} libraries, {img_count} images")
            
            # Save main file and update paths
            archived_blend_path = archive_dir / original_blend_path.name
            self.update_progress(85, 100, f"💾 Saving archived copy: {archived_blend_path.name}")
            bpy.ops.wm.save_as_mainfile(filepath=str(archived_blend_path), copy=True)
            self.update_paths_in_copy(archived_blend_path, collected_assets, original_blend_path)

            zip_path = self.create_zip(archive_dir)
            
            self.update_progress(100, 100, "✅ Archiving complete!")
            
            return {
                'archive_dir': archive_dir,
                'zip_path': zip_path,
                'lib_count': lib_count,
                'img_count': img_count
            }
        
        except Exception as e:
            error_msg = f"❌ Fatal error: {e}"
            print(error_msg)
            import traceback
            traceback.print_exc()
            raise

# --- Blender Operator and UI ---
class PACKER_OT_create_archive(bpy.types.Operator):
    bl_idname = "packer.create_archive"
    bl_label = "Create Asset Archive (.zip)"
    bl_description = "Copies all linked assets and textures into a ready-to-send folder and a ZIP file"

    def execute(self, context):
        try:
            packer = AssetPacker(context)
            results = packer.run()
            
            # Use the timer operator to show the success message
            bpy.ops.packer.show_message_timer('INVOKE_DEFAULT',
                message=f"✅ Archive créée avec succès !\n"
                        f"📁 Vérifiez le dossier 'archive' à côté de votre .blend\n"
                        f"📦 Une archive ZIP a également été créée : {results['zip_path'].name}",
                title="Archivage terminé",
                icon='CHECKMARK'
            )
        
        except Exception as e:
            error_msg = f"❌ Erreur d'archivage:\n{str(e)}"
            print(error_msg)
            import traceback
            traceback.print_exc()
            
            # Use the timer operator to show the error message
            bpy.ops.packer.show_message_timer('INVOKE_DEFAULT',
                message=error_msg,
                title="Erreur d'archivage",
                icon='ERROR'
            )
            return {'CANCELLED'}
            
        return {'FINISHED'}

def menu_func_export(self, context):
    self.layout.operator(PACKER_OT_create_archive.bl_idname, text="Créer une archive d'assets (.zip)")

def register():
    bpy.utils.register_class(PACKER_OT_show_message_timer)
    bpy.utils.register_class(PACKER_OT_create_archive)
    bpy.types.TOPBAR_MT_file_export.append(menu_func_export)

def unregister():
    bpy.utils.unregister_class(PACKER_OT_show_message_timer)
    bpy.utils.unregister_class(PACKER_OT_create_archive)
    bpy.types.TOPBAR_MT_file_export.remove(menu_func_export)

# --- Standard add-on registration ---
if __name__ == "__main__":
    register()
